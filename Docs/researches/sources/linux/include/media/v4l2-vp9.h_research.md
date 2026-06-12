# Research: sources/linux/include/media/v4l2-vp9.h

## Purpose
This header provides VP9 probability-table and adaptation helpers for V4L2 stateless codec drivers. It gives kernel drivers a shared representation of VP9 frame contexts and symbol counts so hardware-specific decoders can update codec probabilities according to VP9 frame headers and decoded symbol statistics.

## Important APIs and Data Structures
`struct v4l2_vp9_frame_context` stores transform, coefficient, skip, prediction, reference, partition, and motion-vector probability tables. `struct v4l2_vp9_frame_mv_context` holds the motion-vector sub-tables. `struct v4l2_vp9_frame_symbol_counts` maps hardware-reported count blocks through pointers, avoiding assumptions about hardware memory layout. Public constants expose VP9 key-frame and default probability tables. The main helpers are `v4l2_vp9_fw_update_probs()`, `v4l2_vp9_reset_frame_ctx()`, `v4l2_vp9_adapt_coef_probs()`, `v4l2_vp9_adapt_noncoef_probs()`, and `v4l2_vp9_seg_feat_enabled()`.

## Control Flow
For each frame, a driver or codec support layer starts with the selected frame context, resets it when frame parameters require reset, applies forward probability deltas parsed from the compressed header, submits the context to hardware, then adapts coefficient and non-coefficient probabilities using symbol counts returned by hardware after decode. Segmentation helpers are used when interpreting per-segment features.

## Dependencies
The header depends on `<media/v4l2-ctrls.h>` for VP9 control structures such as `v4l2_ctrl_vp9_frame` and `v4l2_ctrl_vp9_compressed_hdr`. It also depends on VP9 spec semantics for probability table dimensions and frame-context reset/adaptation rules.

## Integration Points
It integrates V4L2 stateless VP9 controls with decoder drivers that need software-maintained probabilities. Userspace parses frame headers and passes controls; drivers use this header to maintain kernel-side context and to convert post-decode hardware counters into updated probabilities for future frames.

## Risks
The symbol-count structure is pointer-heavy and assumes the caller wires every table to valid hardware output storage with matching dimensions. Wrong frame-context selection, missed resets, or incorrect adaptation flags can corrupt future decode state. The helpers are codec-specific and must track VP9 spec details exactly.

## Test and Build Signals
Build signals require V4L2 control definitions for stateless VP9. Runtime validation should include key-frame resets, inter-frame probability reuse, all four frame-context slots, segmentation feature checks, coefficient and non-coefficient adaptation paths, and conformance streams that expose mismatched probability updates as decode artifacts.
