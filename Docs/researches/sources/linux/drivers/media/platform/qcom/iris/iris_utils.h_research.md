# Research: sources/linux/drivers/media/platform/qcom/iris/iris_utils.h

## Purpose
This header exposes shared Iris helper types, macros, and utility prototypes.

## Important APIs/data structures
It defines `struct iris_hfi_rect_desc`, `struct iris_hfi_frame_info`, `struct iris_ts_metadata`, `NUM_MBS_PER_FRAME()`, and inline `iris_v4l2_type_to_driver()`. It declares capacity, wait, lookup, split-mode, and buffer-completion helpers.

## Control flow
The only inline control flow maps V4L2 output queues to `BUF_INPUT` and all other queue types to `BUF_OUTPUT`. All other behavior is implemented in `iris_utils.c`.

## Dependencies
The header forward-declares `iris_core`, includes `iris_buffer.h`, and assumes V4L2 types are visible through surrounding includes.

## Integration points
Used by stream validation, buffer sizing, HFI response processing, and timestamp metadata handling. The V4L2-to-driver buffer mapping is shared by vb2 and internal buffer paths.

## Risks
The inline queue mapping treats any non-output type as output/capture-side driver buffer, so callers should validate V4L2 queue types before using it. Macroblock math is central to capacity limits and must stay consistent with hardware expectations.

## Test/build signals
Compile coverage catches type visibility problems. Runtime signals include accurate frame-size enumeration, session limit enforcement, timestamp propagation, and queue type mapping during stream-on/off.
