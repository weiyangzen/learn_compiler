# Research: sources/llvm-project/clang/test/CodeGen/2002-04-07-SwitchStmt.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-04-07-SwitchStmt.c`
Purpose: smoke test for switch lowering with fallthrough and default in a loop. Key code is `switch (foo())` with grouped cases and intentional fallthrough to `printf`; integration is compile-only; risk is malformed CFG or case dispatch.
