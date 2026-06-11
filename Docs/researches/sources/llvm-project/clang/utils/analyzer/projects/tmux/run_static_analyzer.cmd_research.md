# Research: sources/llvm-project/clang/utils/analyzer/projects/tmux/run_static_analyzer.cmd

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/tmux/run_static_analyzer.cmd`
Autotools-based build recipe: `./autogen.sh`, then `./configure && make`. Integration role is to exercise non-CMake C projects; study note is that analyzer support here depends on the harness intercepting the compiler inside generated makefiles.
