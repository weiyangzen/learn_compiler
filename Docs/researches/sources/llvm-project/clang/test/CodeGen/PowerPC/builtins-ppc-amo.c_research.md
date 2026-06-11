# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-amo.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-amo.c`
Purpose: CodeGen regression test for PowerPC AMO builtins, checking Clang lowers typed C builtins to the expected `llvm.ppc.amo.*` intrinsics on both `powerpc64le-unknown-unknown` and `powerpc64-ibm-aix` with `-target-cpu pwr9`.

Important symbols/configuration: The test covers load-with-update/load-and-test (`__builtin_amo_lwat`, `ldat`, signed `_s` variants), conditional loads (`*.cond`), stores (`stwat/stdat`), and compare-style forms (`*.csne`). Immediate operands like `0`, `3`, `5`, `8`, `24`, `25` are asserted to survive into the intrinsic call. CHECK lines also verify ABI details such as `signext` vs `zeroext`, pointer capture/writeonly attributes, and TBAA nodes for `int` and `long`.

Dependencies: Depends on Clang builtin definitions, PowerPC backend intrinsic selection, and `FileCheck`. AIX has its own check prefix because function linkage spelling differs (`dso_local` absent in expected text).

Integration role: This file validates the builtin-to-IR boundary for atomics/AMO-style operations before instruction selection. It is especially about semantic preservation of operand width, signedness, and immediate mode bits rather than machine encoding.

Risks: Coverage is broad but shallow: it verifies emitted LLVM IR names and attributes, not execution behavior or invalid-immediate diagnostics. Signed and unsigned variants intentionally map to the same intrinsic in some cases, so correctness relies on ABI/sign-extension behavior being preserved.

Study notes: Watch the pattern that signedness affects parameter attributes, while the intrinsic name often stays width-based (`lwat`, `ldat`). The final TBAA checks matter because these tests also pin the IR metadata shape, which can cause churn if Clang’s metadata emission changes.
