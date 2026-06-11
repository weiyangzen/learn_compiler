# Research: sources/llvm-project/clang/test/CodeGen/kcfi.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kcfi.c`
Purpose: core KCFI CodeGen suite for direct metadata emission, indirect-call checks, weak `__kcfi_typeid_*` module asm, ifunc support, and C++ member function pointers. Important symbols are `f1`-`f6`, `call`, `__call` (opt-out via `no_sanitize("kcfi")`), `ifunc1/2`, and `A::f`. Dependencies are KCFI, optional patchable entry offset, C vs C++ mode, and ifunc support. Integration role: this is the main ABI and IR contract test for KCFI. Risk/study note: address-taken declarations get typeid symbols; non-address-taken locals do not.
