# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-sync.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-sync.c`
- Purpose: broad PPC synchronization/cache-control builtin test, including XL and `__builtin_ppc_*` spellings.
- Important symbols: `__popcntb`, `__eieio`, `__iospace_eieio`, `__isync`, `__lwsync`, `__iospace_lwsync`, `__sync`, `__iospace_sync`, `__dcbfl`, `__dcbflp`, `__dcbst`, `__dcbt`, `__dcbtst`, `__dcbz`, `__fence`.
- Dependencies/config: 32/64-bit runs with distinct `CHECK-32`; pointer alignment differs by ABI width.
- Integration role: ensures memory-order/cache builtins stay mapped to the correct PPC intrinsics and that XL aliases match builtin spellings.
- Risks/study notes: `popcntb` is width-sensitive and uses different intrinsic overloads on 32-bit vs 64-bit; most others are pure side-effect intrinsics.
