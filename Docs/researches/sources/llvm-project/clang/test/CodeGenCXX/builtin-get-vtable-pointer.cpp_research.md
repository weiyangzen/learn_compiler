# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-get-vtable-pointer.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-get-vtable-pointer.cpp`
- Purpose: exhaustive CodeGen coverage for `__builtin_get_vtable_pointer` across plain, multiple, and virtual inheritance, plus Apple pointer-authentication modes.
- Key pieces: namespace `test1`, hierarchy `A/B/Z/C/D/E`, helper `same_type`, accessors `a/b/c/...`, array tests, and `test()`; RUN matrix covers unauthenticated, type-discriminated, address-discriminated, and combined ptrauth.
- Integration / risks / study notes: validates pointer adjustment, virtual-base offset reads, TBAA on vptr loads, and insertion of `llvm.ptrauth.auth` / `llvm.ptrauth.blend`; brittle to ABI offsets (`8`, `-32`), discriminator `48388`, and target-specific IR details.
