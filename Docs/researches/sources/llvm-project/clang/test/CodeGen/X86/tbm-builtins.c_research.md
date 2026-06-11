# Research: sources/llvm-project/clang/test/CodeGen/X86/tbm-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/tbm-builtins.c`
- Purpose: covers TBM bit-manipulation intrinsics, including both direct target intrinsics and algebraic lowering patterns, plus constexpr behavior.
- Key symbols/config: `__bextri_u32/u64`, `__blcfill*`, `__blci*`, `__blcic*`, `__blcmsk*`, `__blcs*`, `__blsfill*`, `__blsic*`, `__t1mskc*`, `__tzmsk*`; target-feature `+tbm`; many C++ array-size constexpr assertions.
- Dependencies/integration: uses `<x86intrin.h>`; some operations map to `llvm.x86.tbm.bextri.*`, many others are expected to simplify to plain add/sub/xor/and/or IR.
- Risks/study notes: good file for understanding which builtin semantics Clang preserves as target intrinsics versus which it strength-reduces immediately. ABI split between 32-bit and 64-bit forms is explicit.
