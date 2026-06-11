# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-constructor-attribute.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-constructor-attribute.c`
Purpose: validates constructor priority ordering on AIX/XCOFF when `-fno-use-cxa-atexit` is used; important symbols are `foo`, `foo2`, `foo3` annotated with constructor priorities `180` and `65535`, and expected `@llvm.global_ctors` ordering; integration role is fixing IR-level representation of AIX constructor registration; risk/study note: same-priority ordering is observable here, so any reordering policy change will break the test.
