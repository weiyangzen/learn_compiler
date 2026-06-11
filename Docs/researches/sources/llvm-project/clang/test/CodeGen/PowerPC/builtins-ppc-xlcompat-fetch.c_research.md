# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fetch.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fetch.c`
- Purpose: verifies XL fetch-and-op builtins lower to LLVM `atomicrmw`.
- Important symbols: add/and/or/swap variants for 32-bit and `long` (`*lp`) forms, e.g. `__fetch_and_add`, `__fetch_and_swaplp`.
- Dependencies/config: Power8 64-bit Linux/Little-Endian.
- Integration role: confirms old XL atomic APIs map onto modern IR atomics with `monotonic` ordering and size-appropriate element types.
- Risks/study notes: these functions ignore the return value of `atomicrmw`; the test is about side-effecting lowering, not API ergonomics.
