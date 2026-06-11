# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4.c`
- Purpose: positive z16 codegen coverage for NNP-assist vector FP16/FP32 conversion builtins.
- Important symbols: single `test_nnp_assist` function, with low/high boundary immediates `0` and `15` for each builtin.
- Configuration: `-target-cpu z16`, `-O2`, zvector enabled.
- Dependencies: `<vecintrin.h>` and SystemZ intrinsics `llvm.s390.vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`.
- Integration role: verifies builtin overloading and immediate forwarding into both IR intrinsic calls and z16 mnemonics.
- Risks: IR checks for `vcfn`/`vcnf` appear typo-prone because they depend on exact textual call formatting.
- Study notes: minimal file; pair with the error variant to understand legality versus lowering.
