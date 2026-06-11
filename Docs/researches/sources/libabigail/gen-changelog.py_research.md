# Research: sources/libabigail/gen-changelog.py

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/gen-changelog.py`
- Purpose: generates GNU-style `ChangeLog` text from git history, optionally starting from a `CHANGELOG_START` tag.
- Important symbols: `process_commit`, `output_commits`, `get_rel_tags`, `find_start_tag`; parses custom `git log` markers `--START-COMMIT--`/`--END-COMMIT--`, strips `git-svn-id`, and synthesizes per-file entries when commit messages lack ChangeLog bullets.
- Dependencies: Python stdlib (`subprocess`, `re`, `sys`) and git CLI (`git log`, `git show-ref`).
- Integration role: wired from the top-level `update-changelog` make target for release-maintenance workflows.
- Risks: parsing is format-sensitive; `release_refs` is populated but effectively unused beyond a swallowed lookup; commit-message heuristics are lossy.
- Study notes: this is a history reformatter, not repo metadata storage; the subject/body fallback logic is the core behavior.
