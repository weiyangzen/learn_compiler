# Research: sources/llvm-project/clang/test/PCH/line-directive-nofilename.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/line-directive-nofilename.h`
Purpose: fixture applying `#line 42` and `#line 100 "foobar.h"` before defining `foo` and `bar`. Dependencies/integration: source-location remapping in PCH. Risk/study note: exact line numbers are the whole point.
