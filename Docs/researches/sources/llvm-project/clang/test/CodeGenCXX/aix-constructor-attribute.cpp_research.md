# Research: sources/llvm-project/clang/test/CodeGenCXX/aix-constructor-attribute.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aix-constructor-attribute.cpp`
- Purpose: Tests lowering of `__attribute__((constructor(priority)))` on AIX/XCOFF when `-fno-use-cxa-atexit` is active.
- Key points: `foo`, `foo2`, and `foo3` become entries in `@llvm.global_ctors` with priorities `180` and `65535`; the global object `t` also contributes normal C++ init/dtor registration, with `_GLOBAL__sub_I__` and `_GLOBAL__D_a`. Study note: useful for AIX-specific ctor ordering and coexistence with ordinary global-object initialization.
