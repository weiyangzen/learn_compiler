# Research: sources/linux/drivers/media/v4l2-core/v4l2-vp9.c

## Purpose
This file provides V4L2 VP9 helper tables and probability-update routines for stateless VP9 decoding. It mirrors parts of the VP9 specification that update frame contexts from compressed header deltas and decoded symbol counts, allowing hardware drivers to share correct probability maintenance logic.

## Important APIs/Data Structures
The exported data includes key-frame Y mode probabilities, key-frame partition probabilities, key-frame UV mode probabilities, and `v4l2_vp9_default_probs`. Exported functions include `v4l2_vp9_fw_update_probs()`, `v4l2_vp9_reset_frame_ctx()`, `v4l2_vp9_adapt_coef_probs()`, `v4l2_vp9_adapt_noncoef_probs()`, and `v4l2_vp9_seg_feat_enabled()`. Core structures come from `<media/v4l2-vp9.h>`, especially `struct v4l2_vp9_frame_context`, `struct v4l2_ctrl_vp9_compressed_hdr`, `struct v4l2_ctrl_vp9_frame`, and `struct v4l2_vp9_frame_symbol_counts`.

## Control Flow
The file begins with large static probability tables used as defaults or key-frame contexts. `v4l2_vp9_fw_update_probs()` applies compressed-header deltas: transform and coefficient probabilities first, then early return for key/intra-only frames, then inter-mode, interpolation-filter, inter/intra, reference-mode, Y-mode, partition, and motion-vector probabilities. `v4l2_vp9_reset_frame_ctx()` resets one or all four frame contexts to defaults for key, intra-only, error-resilient, or explicit reset cases and returns the active frame-context index. Adaptation after decoding uses `merge_prob()` and unrolled tree-specific merge variants to avoid recursion while updating coefficient and non-coefficient probabilities from symbol counts.

## Dependencies
The implementation depends on V4L2 VP9 control definitions, kernel array/clamp/min helpers, module exports, and integer arithmetic helpers. Userspace is expected to parse some syntax, such as compressed-header delta mapping, before providing controls to the kernel.

## Integration Points
Stateless VP9 decoder drivers call these helpers while maintaining per-stream VP9 frame contexts. The helpers integrate V4L2 controls from userspace with driver hardware programming and post-frame adaptation. `v4l2_vp9_seg_feat_enabled()` is a small utility for segmentation-feature bit testing.

## Risks
The probability arrays are dense and dimension-sensitive; incorrect structure layout changes would silently corrupt adaptation. `fastdiv()` supports divisors up to 256 and warns otherwise. The code intentionally replaces recursive spec logic with hand-unrolled variants, so maintaining exact correspondence to the VP9 spec requires care. Some parsing responsibilities are delegated to userspace, so invalid or inconsistent controls can still stress driver assumptions if not validated elsewhere.

## Test/Build Signals
Build signals include successful media V4L2 core compilation and export resolution for VP9-capable drivers. Runtime validation should compare probability contexts against known VP9 conformance vectors after compressed-header update, frame-context reset, coefficient adaptation, non-coefficient adaptation, high-precision motion-vector branches, key/intra-only early return, and segmentation feature checks.
