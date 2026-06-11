# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p7.c

Source group: `group-005171-fa96151dc886`
Grouped report: `Docs/researches/groups/group-005171-fa96151dc886_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p7.c`
- Purpose: positive CodeGen test for POWER7 scalar builtins and their LLVM intrinsic mappings.
- Configuration: compiles with `%clang_cc1 -emit-llvm` for `powerpc64-unknown-unknown -target-cpu pwr7` and additionally `powerpc64le-unknown-unknown -target-cpu pwr8`; `FileCheck` validates emitted IR.
- Important symbols: `test_divwe`, `test_divweu`, `test_divde`, `test_divdeu`, `test_bpermd`; each uses local scalar operands and returns the builtin result.
- Dependencies: builtins `__builtin_divwe`, `__builtin_divweu`, `__builtin_divde`, `__builtin_divdeu`, `__builtin_bpermd`; expected LLVM intrinsics `@llvm.ppc.divwe`, `divweu`, `divde`, `divdeu`, `bpermd`.
- Integration role: confirms Clang accepts these scalar builtins on supported 64-bit PPC targets and emits target intrinsics rather than generic expansions.
- Risks: coverage is narrow and only checks presence of the intrinsic call, not corner-case typing or operand legality.
- Study notes: the second run on `powerpc64le` with `pwr8` shows the builtins remain valid on later CPUs; pair this with the disabled test to understand the target-availability boundary.
