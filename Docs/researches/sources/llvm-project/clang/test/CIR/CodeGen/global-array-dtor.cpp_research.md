# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-array-dtor.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-array-dtor.cpp`
- Purpose: isolates global array destructor registration and lowering, especially `__cxa_atexit` emission for a sole array-dtor case.
- Important symbols: `ArrayDtor`, global `arrDtor[16]`, helper `__cxx_global_array_dtor`, init thunk `__cxx_global_var_init`, module init `_GLOBAL__sub_I_*`.
- Dependencies/integration: exercises CIR pre-lowering dtor regions (`cir.array.dtor`), lowering to reverse iteration with `cir.ptr_stride`, and runtime registration via `__cxa_atexit`.
- Risks/study notes: comments note classic codegen uses `ptr null` and references `@arrDtor` directly inside the helper, so CIR parity is semantic rather than textual.
