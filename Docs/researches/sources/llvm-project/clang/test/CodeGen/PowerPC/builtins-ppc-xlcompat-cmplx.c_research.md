# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cmplx.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cmplx.c`
- Purpose: validates XL complex-constructor builtins `__cmplx`, `__cmplxf`, and `__cmplxl` across 32/64-bit, endian, and AIX/Linux ABI differences.
- Important symbols: `testcmplx`, `testcmplxf`, `test_xl_cmplxl`; checks focus on aggregate layout/return strategy rather than special math.
- Dependencies/config: multiple triples with distinct check prefixes (`64BIT`, `64BITLE`, `64BITAIX`, `32BIT`, `32BITLE`, `32BITAIX`).
- Integration role: this is ABI-sensitive frontend testing; it ensures complex values are materialized in the target’s expected aggregate form and calling convention.
- Risks/study notes: AIX differs materially in alignments and, for `long double _Complex`, the visible checked type is `{ double, double }` rather than `ppc_fp128` aggregate handling used elsewhere; study this file if investigating PPC complex ABI conventions.
