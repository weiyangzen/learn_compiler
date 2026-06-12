# Research: sources/linux/drivers/media/platform/verisilicon/hantro_vp9.h

## Purpose
This header defines the VP9 probability and symbol-count memory layouts used by the Hantro G2 decoder. The structs model hardware-visible probability tables and hardware-written decode statistics so the VP9 init/done paths can share a stable binary layout.

## Important APIs/Data Structures
- `struct hantro_g2_mv_probs`: motion-vector probability groups including joint, sign, class, fractional, high-precision, and bit probabilities.
- `struct hantro_g2_probs`: inter/intra mode, transform, partition, interpolation, skip, reference, MV, and coefficient probabilities used by non-keyframe contexts.
- `struct hantro_g2_all_probs`: full probability table with keyframe y/uv mode data, segmentation/reference metadata, and embedded `struct hantro_g2_probs`.
- `struct mv_counts`: hardware-written motion-vector symbol counts.
- `struct symbol_counts`: hardware-written VP9 counts for modes, references, transforms, skip, MV, coefficient, and EOB statistics.

## Control Flow
There is no executable control flow in this header. Its field order and dimensions define how `hantro_vp9.c` allocates the probability/count regions and how pointer mappings are built for V4L2 VP9 probability updates.

## Dependencies
- Relies on Linux integer types, either directly through include chains or from the C files that include it.
- Shares dimensions with V4L2 VP9 probability/count handling in `hantro_vp9.c`.
- The structs are consumed by the hardware-facing G2 VP9 decode path and must match the hardware memory contract.

## Integration Points
- `hantro_vp9_prob_tab_size()` rounds `sizeof(struct hantro_g2_all_probs)` to size the probability table in the VP9 `misc` buffer.
- `hantro_vp9_count_tab_size()` rounds `sizeof(struct symbol_counts)` to size the hardware counter table.
- `init_v4l2_vp9_count_tbl()` takes pointers into `struct symbol_counts` fields and exposes them through `ctx->vp9_dec.cnts`.
- Codec done logic can read hardware counts using the same layout to update VP9 probabilities.

## Risks
- Struct packing is implicit C layout rather than an explicitly packed attribute; inserted fields or changed dimensions alter the hardware ABI.
- Padding fields are part of the expected memory layout and should not be removed as cosmetic cleanup.
- The `tx16x16_count[2][3]` shape differs from the V4L2 view mentioned in `hantro_vp9.c`, so callers must preserve special-copy behavior.
- Coefficient and EOB arrays are deeply nested; dimension mistakes may compile but map the wrong counts.

## Test/Build Signals
- Compile-time `sizeof` use will catch only gross syntax errors, not semantic layout drift.
- VP9 streams that rely on adaptive probabilities and varied transform sizes are the best functional signal for this header.
- Hardware counter dumps or probability-update comparison against software decode can reveal field-order problems.
