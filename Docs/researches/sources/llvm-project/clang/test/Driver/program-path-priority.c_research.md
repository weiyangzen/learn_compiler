# Research: sources/llvm-project/clang/test/Driver/program-path-priority.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/program-path-priority.c`
Purpose: complex search-order test for external GCC tool discovery. Important mechanisms are synthetic symlinked `clang`, temporary fake tools, `PATH`, `-B` prefixes, default-triple probing, and checks around precedence of `<triple>-gcc`, plain `gcc`, program path, PATH, and prefix directories. Integration role: documents and locks driver tool-resolution policy. Risk/study note: this is stateful and shell-heavy, so failures can be subtle; it is one of the best files for understanding real tool lookup precedence.
