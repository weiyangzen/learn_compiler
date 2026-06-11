# Research: sources/llvm-project/clang/test/Driver/print-search-dirs.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-search-dirs.c`
Purpose: validates `-print-search-dirs` output composition. Important dependencies are non-Windows execution, `COMPILER_PATH`, `-B` prefixes, FreeBSD sysroot inputs, and checks that program search order includes `b1:b2:cpath1:cpath2:...` while libraries point into the sysroot’s `/usr/lib`. Integration role: regression test for search-path reporting rather than actual tool execution. Risk/study note: environment dependence makes ordering bugs visible.
