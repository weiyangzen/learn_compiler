# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/check_alphabetical_order.py

## Purpose
Normalizes and checks alphabetical ordering in clang-tidy documentation, specifically `docs/clang-tidy/checks/list.rst` and selected sections of `docs/ReleaseNotes.rst`. It also reports duplicate entries in the "Changes in existing checks" release-notes section.

## Important APIs/Data Structures
Important regexes are `DOC_LABEL_RN_RE` and `DOC_LINE_RE`. Data structures include `BulletBlocks`, `ScannedBlocks`, `BulletItem`, and duplicate occurrence tuples. Main helpers are `normalize_list_rst`, `normalize_release_notes`, `find_heading`, `_find_section_bounds`, `_scan_bullet_blocks`, `_parse_bullet_blocks`, `sort_blocks`, `find_duplicate_entries`, `process_checks_list`, and `process_release_notes`.

## Control Flow
`main()` optionally writes normalized content to `--output`; otherwise it updates docs in place. List normalization finds csv-table blocks and sorts indented `:doc:` rows by label. Release-notes normalization processes "New checks", "New check aliases", and "Changes in existing checks" from bottom to top, preserving prefixes/suffixes while sorting bullet blocks. Duplicate detection is performed only after ordering is already normalized.

## Dependencies
Uses Python standard modules only: `argparse`, `collections`, `io`, `operator`, `os`, `re`, `sys`, and typing helpers. It depends on clang-tools-extra documentation layout and release-notes heading style using caret underlines.

## Integration Points
Used as a documentation lint/normalization helper, likely through tests or review workflows that compare generated output. The `-o` mode supports lit-style checks that diff expected normalized output against source docs.

## Risks
Parsing is deliberately lightweight and tied to current RST formatting. Nested bullets, multiline doc labels, and heading-boundary detection are handled, but unusual RST structures could be sorted incorrectly or treated as suffix content. Duplicate detection keys are extracted from first bullet text and may be approximate.

## Test/Build Signals
Direct unit coverage is present in `check_alphabetical_order_test.py`. The script returns `3` for duplicate release-note entries once ordering is clean, and `0` when it only writes normalized output for diff-based failure.
