# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-build-pair-mma.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-build-pair-mma.c`
Purpose: Checks endian-sensitive lowering of MMA/VSX “build” builtins that assemble `__vector_quad` and `__vector_pair` values from vector components.

Important symbols/configuration: `__builtin_mma_build_acc` must lower to `@llvm.ppc.mma.assemble.acc`; `__builtin_vsx_build_pair` must lower to `@llvm.ppc.vsx.assemble.pair`. The `CHECK-LE` and `CHECK-BE` prefixes prove operand order reverses between little- and big-endian targets. `CHECK-LE-NOOPT` additionally locks down the unoptimized stack/alloca form at `-O0`.

Dependencies: Depends on Power10 target support (`-target-cpu pwr10`), special frontend types `__vector_quad` and `__vector_pair`, and backend knowledge of endian lane ordering. TBAA metadata for these opaque vector aggregate types is also checked.

Integration role: This is a precise ABI-facing test for how Clang constructs wide MMA container types in LLVM IR. Operand ordering is the important semantic, since the same source builtin must produce different intrinsic argument order across endianness.

Risks: The local variables `vq` and `vp` are loaded but unused except to force type materialization; that makes the test partly about optimization behavior. Any change in `-O0` IR shape or alloca strategy can cause brittle failures without semantic regressions.

Study notes: The source is intentionally simple, but the checks capture three layers: type materialization, endian-aware argument permutation, and metadata/alignment for 64-byte and 32-byte stores.
