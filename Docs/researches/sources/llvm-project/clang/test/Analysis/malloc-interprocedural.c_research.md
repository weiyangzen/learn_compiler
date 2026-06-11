# Research: sources/llvm-project/clang/test/Analysis/malloc-interprocedural.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-interprocedural.c`
- Purpose: interprocedural malloc-checker regression suite for wrapper alloc/free functions, leak tracking, noreturn paths, and post-call state cleanup.
- Key configuration: `unix.Malloc` with inline stack depth 5.
- Important symbols: `my_malloc1`, `my_malloc2`, `my_free1`, `reshape`, `fooWithEmptyReturn`, and multiple `test*` cases.
- Dependencies: simulator header for standard prototypes plus `exit`/`memcpy`/`strlen`.
- Integration role: confirms ownership flows through simple wrappers and that call-exit cleanup does not mask UAF or leaks.
- Risks/study notes: includes a deliberate TODO (`test5`) and regression around dead-binding removal before each call.
