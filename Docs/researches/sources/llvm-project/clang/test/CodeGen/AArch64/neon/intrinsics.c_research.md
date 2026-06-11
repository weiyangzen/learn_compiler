# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c/chunk-1acb0853d063-00001-of-00002_research.md` |
| 2 | 262144-264267 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c/chunk-1acb0853d063-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1acb0853d063-00001-of-00002`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c`

Partial view of a Clang CodeGen regression test for AArch64 NEON ACLE intrinsics, specifically the ClangIR-enabled subset. The file compiles the C source with `%clang_cc1_cg_arm64_neon`, optionally through `-fclangir`, then checks emitted LLVM IR and CIR with `FileCheck` after `opt -passes=mem2reg,sroa`.

Important configuration: it requires `aarch64-registered-target || arm-registered-target`, includes `<arm_neon.h>`, and uses check prefixes `ALL`, `LLVM`, and conditionally `CIR`. The top comment says this was split from `clang/test/CodeGen/AArch64/neon-intrinsics.c` so ClangIR-supported builtins can be tested separately until ClangIR coverage is complete.

Visible test symbols are small `test_*` wrappers around NEON intrinsics. Covered groups include maximum/minimum across vector, saturating scalar shifts, negate, compare-equal-zero, absolute difference and accumulate, maximum/minimum and pairwise minimum, square root, widening multiply, polynomial multiply, vector shifts left/right, bitwise select, fixed-point conversions, rounding shifts, rounding shift-right-and-accumulate, addition across vector, and widening addition across vector. Expected LLVM lowering is checked against LLVM reduction intrinsics, AArch64 NEON intrinsics such as `llvm.aarch64.neon.sabd`, `uabd`, `smax`, `umin`, `fminnm`, `srshl`, `urshl`, `vcvt*`, and ordinary IR ops like `icmp`, `fcmp`, `add`, `shl`, `ashr`, `lshr`, `and`, `or`, `xor`, and `bitcast`.

Dependencies are test-infrastructure-heavy: Clang lit substitutions, FileCheck, `opt`, the AArch64/ARM targets, ClangIR support behind `%if cir-enabled`, and the compiler’s NEON header/builtin definitions. The source itself is not production code; its integration role is to pin ABI- and IR-relevant lowering behavior for ACLE intrinsics in both direct LLVM CodeGen and ClangIR-to-LLVM paths.

Risks and study notes: several checks are intentionally sensitive to current lowering details, especially extra bitcasts, SROA artifacts, and single-lane vector handling. Some visible lines use `CHECK:` even though the RUN lines pass `--check-prefixes=ALL,LLVM`, so those expectations appear inactive unless another unseen RUN line enables `CHECK`. CIR labels sometimes match intrinsic helper names rather than `test_*` wrappers, consistent with the file note about an extra AST/CIR call that disappears in LLVM IR. There are visible TODOs for incomplete intrinsic groups, and the chunk ends mid-test at `test_vaddlvq_s16`, so coverage after that point is unknown from this prompt.

### Chunk 2: `chunk-1acb0853d063-00002-of-00002`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c`

Partial Clang codegen test chunk for AArch64 NEON reduction intrinsics. The visible functions verify that C NEON builtins lower to the expected CIR and LLVM IR intrinsics for vector add-long-across-lanes operations.

Important symbols:

- `test_vaddlvq_s16(int16x8_t a) -> int32_t`
  - Expects signed lowering to `aarch64.neon.saddlv`.
  - LLVM intrinsic: `@llvm.aarch64.neon.saddlv.i32.v8i16`.

- `test_vaddlvq_s32(int32x4_t a) -> int64_t`
  - Signed widening lane sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.saddlv.i64.v4i32`.

- `test_vaddlvq_u8(uint8x16_t a) -> uint16_t`
  - Unsigned lowering to `aarch64.neon.uaddlv`.
  - CIR expects an intrinsic result as `!u32i`, then integral cast to `!u16i`.
  - LLVM expects call returning `i32`, followed by `trunc i32` to `i16`.

- `test_vaddlvq_u16(uint16x8_t a) -> uint32_t`
  - Unsigned widening sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.uaddlv.i32.v8i16`.

- `test_vaddlvq_u32(uint32x4_t a) -> uint64_t`
  - Unsigned widening sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.uaddlv.i64.v4i32`.

Dependencies visible in the chunk are AArch64 NEON vector typedefs such as `int16x8_t`, `int32x4_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, and intrinsic declarations such as `vaddlvq_s16`, `vaddlvq_s32`, `vaddlvq_u8`, `vaddlvq_u16`, and `vaddlvq_u32`. The test also depends on FileCheck-style prefixes `LLVM` and `CIR`.

Integration role: this chunk guards Clang’s lowering path for NEON `vaddlvq_*` intrinsics into both CIR intrinsic calls and LLVM AArch64 target intrinsics. It is ABI/binary-tooling relevant because incorrect signedness, vector lane type, result width, or truncation behavior would change generated IR and potentially emitted machine code semantics.

Risks and study notes:

- Signed and unsigned variants must map to `saddlv` vs `uaddlv`; mixing them would silently change arithmetic semantics.
- Return widths are important: `u8` visibly lowers through a wider `i32` intrinsic result and truncates to `i16`.
- Check labels differ between LLVM and CIR comments, e.g. `LLVM-LABEL: @test_*` while `CIR-LABEL` names omit `test_`; this appears intentional in the visible test expectations.
- The chunk is partial, so file-level includes, run lines, target features, and earlier/later intrinsic coverage are not visible here.
