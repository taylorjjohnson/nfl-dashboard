# NFL week dashboard

A quick view of the current NFL week: matchups, kickoff, stadium and roof, weather, betting lines,
player props and injuries. Everything is in `index.html` (HTML, CSS and JavaScript). There is no build
step, server, dependency, API key or stored data; the browser fetches everything live.

This was a deliberate choice: Node was considered and put off until a feature needs it (saved line history,
several sportsbooks, touchdown odds or anything else with an API key, alerts).

## Status and next steps

The page works locally. Built so far: week picker, day tabs, Today and Refresh, pinned header,
"At a glance" summary, game tiles, weather badges, collapsible player props.

Next goal: use it on an iPhone and share it with a friend.

1. Commit and push to GitHub (check the commit email first, see "Public repo" below).
2. Turn on GitHub Pages: Settings > Pages > deploy from branch `main`, root folder.
3. Add a Home Screen icon (`apple-touch-icon`) and a `noindex` meta tag, and check the layout at iPhone size.
4. Open the live link in Safari, then Share > Add to Home Screen.

Offered, not decided: pinning the day tabs under the header, an "outdoor only" or "bad weather" filter,
touchdown scorer odds from a paid API.

Not yet confirmed: that the page loads live ESPN data in a normal browser. Automated tests used saved
responses (see "Testing"). ESPN's terms of use have not been checked either.

## Data sources

All are called straight from the browser and send `Access-Control-Allow-Origin: *`.

| Data | URL |
|---|---|
| Games, scores, lines, calendar | `site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=17&dates=2026` (`dates` is the season year; no query means the current week) |
| Injuries | `site.api.espn.com/apis/site/v2/sports/football/nfl/injuries` |
| Rosters (player ID to name) | `site.api.espn.com/apis/site/v2/sports/football/nfl/teams/{id}/roster` |
| Player props | `sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/{id}/competitions/{id}/odds/100/propBets?limit=1000&page=1` (100 is DraftKings) |
| Weather | `api.open-meteo.com/v1/forecast`, one call for all stadiums |

The ESPN feeds are unofficial and can change without notice. Keep fetching (the "Data" section of the
script) separate from drawing (the "Display" section) so a source can be swapped.

### Things learned about the data

- Lines disappear once a game is final. Opening and current lines are given, but no steps in between.
- ESPN only says indoor yes/no, and lists SoFi as outdoor. Roof types and coordinates come from the
  `STADIUMS` table, keyed by ESPN venue ID. It was written from general knowledge and covers every 2026
  regular-season venue. Unknown venues fall back to ESPN's indoor flag and get no forecast.
- The injuries feed includes healthy players ("Active") and healthy scratches ("Coach's Decision"). Both are
  filtered out.
- "Out" often refers to last week's game. If ESPN's estimated return date is on or before the next game,
  the player is marked "may return".
- Week 18 kickoffs (`timeValid: false`) and playoff teams are TBD until the league sets them.
- Props: over and under are separate entries with the same number. No prices were seen, and touchdown scorer
  entries had no odds. A 404 means nothing is posted yet. A game can have over 1,600 entries across several
  pages, so props load only when the section is opened.

## Behavior to keep

- Opens on the current week, or the next one if every game is final. `?week=2-17` opens a given week
  (1 preseason, 2 regular season, 3 playoffs).
- The tab shown is the one the user picked, otherwise the first day with games left to play. Today goes to
  today's tab, or that same fallback.
- Refreshes every 5 minutes while visible, keeping the chosen tab and any open sections.
- The header is pinned; the summary, status line and day tabs scroll away.
- Weather flag cutoffs are in `FLAGS`: wind 15+ mph, gusts 25+, rain or snow chance 50%+, 25°F or below,
  from kickoff to three hours later. Only open-air games are flagged.
- Weather badges: green for no concerns or a dome, yellow for a flag, gray when it's rough outside a stadium
  with a roof, and none without a forecast. Green must always mean the weather was checked or can't matter.
- Player props sit directly under the spread and over/under, closed by default, and show before kickoff only.
- If one source fails, the rest still shows, with a message saying what is missing.
- Insert feed text through the `el()` helper, never as HTML.

## Testing

- Developed on Windows without Node or Python. Git Bash, PowerShell, Chrome and Edge are available.
- ESPN returns 403 to headless Chrome, which shows up as a CORS error. Don't disguise the browser to get
  around it. Instead, save responses with `curl`, and test a copy of the page that has a script ahead of the
  main one replacing `fetch` with those responses. Open-Meteo works headless.
- Useful Chrome flags: `--headless=new --virtual-time-budget=12000 --enable-logging=stderr --screenshot=...`.
  Screenshots of a scrolled page come out blank, so load the page in an iframe for those.
- Check about 390px and 1300px wide, and these cases: mid-week with finals, a full Sunday, Week 18 (TBD),
  playoffs with no teams, and a failed source.
- Keep test copies and saved responses out of the repo.

## Public repo

Treat everything here as public: no keys, personal details or email addresses in files. Before the first
commit, check `git config user.email`; use GitHub's `noreply` address if the real one should stay private.
