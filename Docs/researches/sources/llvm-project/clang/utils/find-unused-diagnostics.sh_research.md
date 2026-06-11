# Research: sources/llvm-project/clang/utils/find-unused-diagnostics.sh

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/find-unused-diagnostics.sh`
Shell script that extracts diagnostic IDs from `Diagnostic*.td`, scans source trees for uses, and prints set differences via `comm`. It depends on `grep`, `find`, `sort`, and process substitution; integration is maintenance of diagnostic definitions. Main risks are false positives/negatives from regex-only matching and brittle word-splitting if file paths ever contain whitespace.
