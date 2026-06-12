# Research: sources/linux/scripts/checkkconfigsymbols.py

## Purpose

`checkkconfigsymbols.py` finds Kconfig symbols that are referenced in source or Kconfig expressions but not defined in Kconfig files. It can check the current tree, a specific commit, a diff range, suggest similar symbols, and optionally list commits that changed a missing symbol.

## Important APIs and Data Structures

- Regex constants identify Kconfig files, symbol definitions, Kconfig expressions, source `CONFIG_` references, numeric values, and quoted strings.
- CLI handling in `parse_options()` supports `--commit`, `--diff`, `--find`, `--ignore`, `--sim`, `--force`, and color control.
- Git/process helpers include `execute()`, `reset()`, `tree_is_dirty()`, `get_head()`, and `find_commits()`.
- Symbol scanners include `get_files()`, `check_symbols()`, `parse_source_file()`, `parse_kconfig_file()`, and multiprocessing helpers.

## Control Flow

`main()` calls `print_undefined_symbols()`. Options are validated first, including safeguards against running commit/diff checks on a dirty tree unless `--force` is used. For current-tree checks, `check_symbols()` partitions tracked files across worker processes, parses source files for `CONFIG_*` references, parses Kconfig files for definitions and expression references, inverts the reference map, filters known false positives and `_MODULE` aliases, then reports undefined symbols.

For commit or diff mode, the script saves HEAD, hard-resets to the before and after refs to compute undefined symbol sets, reports newly introduced undefined references, and resets back to the original HEAD. Similar-symbol output uses `difflib.get_close_matches()` against defined Kconfig symbols.

## Dependencies

It depends on Python 3, Git, multiprocessing, and a clean Git worktree for ref-changing modes. It uses `git ls-files` as the file universe and intentionally skips `.git`, changelogs/logs, directories, and `tools/`.

## Integration Points

The script is a developer and CI lint helper for Kconfig hygiene. It ties together source-level `CONFIG_` usage, Kconfig definitions, and Git history to find newly introduced undefined configuration symbols.

## Risks

Commit and diff modes run `git reset --hard`, which can destroy uncommitted work if safeguards are bypassed with `--force`. Regex parsing can miss complex Kconfig syntax or count false positives in source comments/strings. Multiprocessing means errors can be less direct to trace. The `tree_is_dirty()` check only treats certain porcelain status letters as dirty.

## Test and Build Signals

Signals include no output for a clean current tree, undefined-symbol reports with referencing files and similar-symbol suggestions when issues exist, safe refusal on dirty trees for ref-changing modes, and successful reset back to the original HEAD after commit/diff analysis.
