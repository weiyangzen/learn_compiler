# Research: sources/llvm-project/clang/tools/clang-format/clang-format.py

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-format/clang-format.py`
Purpose: minimal Vim integration that formats current line/range/full diff and restores cursor position. Important symbols/config: Vim globals for binary/fallback style, `get_buffer`, diff-based `l:formatdiff` support, byte-accurate cursor conversion, and parsing the first stdout line as JSON from `clang-format --cursor`. Dependencies/integration: depends on `clang-format`’s stable cursor-output protocol and Vim Python embedding; applies edits by sequence-diffing old vs new buffer contents. Risks/study notes: encoding and byte/column conversion are correctness-critical; assumes formatter returns a JSON header followed by content; on crash/no stdout it only prints diagnostics.
