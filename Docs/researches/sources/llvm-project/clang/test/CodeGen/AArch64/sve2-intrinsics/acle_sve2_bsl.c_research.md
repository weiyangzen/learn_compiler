# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl.c`
Purpose: verifies `svbsl` bitwise select intrinsics across signed/unsigned element widths and scalar-third-operand forms. Important symbols/configuration: standard four-part `SVE_ACLE_FUNC`; RUN lines require `+sve2` and exercise C, C++, and overloaded names. Dependencies/integration: all wrappers lower to `llvm.aarch64.sve.bsl.*`; `_n_` variants check scalar broadcast before the intrinsic call, showing Clang’s front-end expansion rather than a dedicated scalar LLVM intrinsic. Risks/study notes: because signed and unsigned wrappers share the same IR opcode shape, this file mainly protects ACLE name resolution, type mapping by lane width, and consistent splat generation.
