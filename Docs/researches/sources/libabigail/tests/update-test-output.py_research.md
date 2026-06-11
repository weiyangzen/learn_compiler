# Research: sources/libabigail/tests/update-test-output.py

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/update-test-output.py`
- Purpose: developer helper that turns unified diff output from failing test runs into `cp <generated> <reference>` commands for updating checked-in expectations.
- Important symbols/config: `main()` parses only `-h/--help`; `process()` looks for `---` and `+++` diff headers with regexes and prints `cp source dest` when it finds a pair.
- Dependencies/integration/risks/study notes: it assumes GNU-style `diff -u` header formatting with tab-separated timestamps (`\t` in the regex). If the diff producer omits timestamps or formats headers differently, the script will miss updates.
