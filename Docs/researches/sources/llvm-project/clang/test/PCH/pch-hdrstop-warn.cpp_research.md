# Research: sources/llvm-project/clang/test/PCH/pch-hdrstop-warn.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-hdrstop-warn.cpp`
Purpose: validates warning behavior for unsupported `#pragma hdrstop("name.pch")` syntax during hdrstop PCH creation/use. The key configuration is `-pch-through-hdrstop-create` with `-fms-extensions`; the only semantic content is the pragma itself and the expected warning. Risk is parser acceptance or silent ignoring of unsupported hdrstop filename arguments.
