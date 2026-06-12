# Research: sources/linux/scripts/check-sysctl-docs

## Purpose

`check-sysctl-docs` is a gawk script that compares documented sysctl entries with entries registered in source files for a selected sysctl table.

## Important APIs and Data Structures

- Required variable `table` selects the sysctl path to check, such as `kernel`.
- Arrays include `documented`, `entries`, `file`, `seen`, and `vars`.
- Functions `trimpunct()` and `printentry()` normalize documentation tokens and report implementation entries.
- Pattern actions parse RST section titles, `struct ctl_table` definitions, `.procname` fields, `UCOUNT_ENTRY()`, `register_sysctl*()`, `kmemdup()`, and `__register_sysctl_table()`.

## Control Flow

The first input file is documentation. The script treats lines before `====` underline markers as section titles, skips known non-entry headings, tokenizes titles, and records documented sysctl names. Subsequent files are source files. For each file, it tracks the current `ctl_table`, collects proc names in that table, records source file ownership, and prints entries when matching registration calls attach the table under the requested path. At `END`, it reports documented entries that were never seen in implementation.

## Dependencies

It depends on GNU awk through `/usr/bin/env -S gawk -f`. It expects Linux sysctl source patterns to use recognizable `struct ctl_table` arrays and registration functions. The caller supplies the documentation file first, then implementation files.

## Integration Points

Developers can run it with documentation under `Documentation/admin-guide/sysctl/` and source files found by `git grep -l register_sysctl`. It helps keep admin-guide sysctl documentation synchronized with registered proc sysctl entries.

## Risks

The parser is pattern-based and can miss dynamically constructed tables or unfamiliar registration wrappers. Documentation title parsing may over-tokenize multi-entry headings or skip legitimate headings matching the skiplist. It reports by entry name, so duplicate names in different contexts need careful interpretation.

## Test and Build Signals

Signals include no unexpected `No implementation for ...` lines for a documented table, printed implemented entries annotated as documented when matched, and useful debug traces when invoked with `-vdebug=1`.
