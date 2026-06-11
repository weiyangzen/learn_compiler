# Research: sources/libabigail/update-copyright.sh

Source group: `group-004750-d21ce58dd233`
Grouped report: `Docs/researches/groups/group-004750-d21ce58dd233_research.md`

## `sources/libabigail/update-copyright.sh`
Purpose: maintenance script that bulk-updates copyright year strings in top-level source subdirectories.

Important symbols/configuration:
- Hard-coded year transition: `oldyear=2024`, `newyear=2025`.
- Iterates only `src include tools tests` and only extensions `cc` and `h`.
- Runs two `sed -i -r` substitutions per file:
  - converts ranges ending in `2024` to end in `2025`
  - converts single-year `2024` notices into `2024-2025`

Dependencies:
- POSIX shell plus external `find` and GNU-style `sed` with `-i -r`.
- Assumes repository layout with those four directories at the script’s working directory.

Integration role:
- Repository hygiene tooling, not build/runtime code.
- Intended for license-header maintenance across a constrained file set.

Risks:
- The search is `-maxdepth 1`, so nested source files are skipped.
- Unquoted `find` pattern `*.$ext` relies on shell behavior and current directory contents; if matching files exist in the caller’s cwd, glob expansion could alter the command before `find` sees it.
- Hard-coded years make it one-shot and require manual edits every cycle.
- `sed -i -r` is not portable to all `sed` implementations.

Study notes:
- This is narrowly scoped and intentionally simple; it is safe only if invoked from the expected repo root with GNU userland.
- If reused, first harden quoting and recurse policy before expanding coverage.
