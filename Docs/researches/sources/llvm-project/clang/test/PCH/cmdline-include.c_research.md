# Research: sources/llvm-project/clang/test/PCH/cmdline-include.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cmdline-include.c`
Purpose: validates PCH interaction with `-include` on the command line, whether the PCH already included one header or the TU adds one after import. Important symbol is `int g = x1 + x2;`. Dependencies/integration: include ordering and command-line include replay. Risk/study note: good sanity test that PCH does not swallow later `-include`s.
