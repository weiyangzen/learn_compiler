# Research: sources/llvm-project/clang/tools/clang-format/clang-format-sublime.py

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-format/clang-format-sublime.py`
Purpose: minimal Sublime Text command that formats current selections or cursor regions in-memory. Important symbols/config: `ClangFormatCommand.run`, global `binary`/`style`, repeated `--offset`/`--length` plus `--assume-filename`, and viewport preservation after replacement. Dependencies/integration: shells out to `clang-format`, replaces entire buffer contents, and restores selections/viewport using Sublime APIs. Risks/study notes: assumes subprocess output fully replaces buffer; stderr is just printed; repeated `--assume-filename` arguments are tolerated but slightly sloppy.
