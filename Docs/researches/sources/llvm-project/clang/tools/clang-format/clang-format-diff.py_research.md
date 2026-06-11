# Research: sources/llvm-project/clang/tools/clang-format/clang-format-diff.py

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-format/clang-format-diff.py`
Purpose: post-processes unified diffs and formats only changed line ranges by invoking `clang-format` with repeated `--lines` arguments. Important symbols/config: argparse options for `-i`, `-p`, regex filters, include sorting, styles, and binary path; change extraction is driven by regexes over `+++` and `@@` lines. Dependencies/integration: thin orchestration layer over the `clang-format` executable, optionally emits a second unified diff using Python `difflib`. Risks/study notes: path handling is entirely based on diff text; deleted/zero-line hunks and regex selection are subtle correctness points; failure mode is direct subprocess return code propagation.
