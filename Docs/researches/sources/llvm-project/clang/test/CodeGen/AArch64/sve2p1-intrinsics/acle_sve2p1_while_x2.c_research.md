# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_while_x2.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_while_x2.c`
- Purpose: Tests `_x2` while-predicate forms that return `svboolx2_t`, validating lowering of two-predicate results for `whilege/gt/le/lt` across signed and unsigned 64-bit scalar inputs.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3)` appends `_x2`; `ATTR` follows the same SME/SVE streaming rules as other SVE2.1 tests; return type is IR tuple `{ <...i1>, <...i1> }`.
- Dependencies: `<arm_sve.h>`, AArch64 SVE2.1/SME2 feature combinations, `opt -passes=mem2reg,tailcallelim`, and dual C/C++ check prefixes.
- Integration role: Confirms direct lowering to `llvm.aarch64.sve.while*.x2.*` intrinsics. `b8` forms already match `svbool` shape, while `b16/b32/b64` require `extractvalue` plus `llvm.aarch64.sve.convert.to.svbool.*` on each tuple member before rebuilding `svboolx2_t`.
- Risks: The test is structural and brittle around IR tuple/convert sequences; it does not cover runtime predicate contents or tuple ABI use outside direct return.
- Study notes: Unsigned ACLE spellings again map to unsigned LLVM predicates (`whilehs/hi/ls/lo`) even though the source function names remain `svwhilege/gt/le/lt_*_u64`.
