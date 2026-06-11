# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-macros.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-macros.c`
- Purpose: broad XL-compat macro/builtin surface test covering scalar helpers, allocation, fused ops, cache hints, memcpy/memset-style wrappers, FPSCR helpers, and a few 64-bit-only arithmetic ops.
- Important symbols: `__abs/__labs/__llabs`, `__alloca`, `__bpermd`, `__divde/__divdeu/__divwe/__divweu`, `__fmadd/__fmadds`, `__alignx`, `bcopy`, `bzero`, `__dcbf`, `__readflm`, `__setflm`, `__setrnd`.
- Dependencies/config: manual `size_t` typedef and declarations for `bcopy`/`bzero`; split 32/64-bit checks.
- Integration role: acts as a compatibility umbrella ensuring many legacy PPC/XL spellings still lower to modern LLVM intrinsics or libc-style IR.
- Risks/study notes: several items are generic rather than PPC-only (`alloca`, memmove/memset, `llvm.abs`, `llvm.fma`); the mixed scope is intentional because XL exposes them through macro-style builtins.
