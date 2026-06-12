# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu_buffer.h

## Purpose
This header defines Iris VPU codec buffer sizing constants and inline size calculators for decoder-side internal buffers. It is a contract file: callers use it to derive allocation sizes for H.264, H.265, VP9, AV1, metadata, command, slice, and line-buffer resources before handing buffers to firmware.

## Important APIs/Data Structures
The public API is `iris_vpu_buf_size()`, `iris_vpu33_buf_size()`, `iris_vpu4x_buf_size()`, and `iris_vpu_buf_count()`, all keyed by `struct iris_inst` and `enum iris_buffer_type`. Inline calculators include H.264 helpers such as `size_h264d_lb_fe_top_data()`, `size_h264d_qp()`, and AV1 helpers such as `size_av1d_lb_fe_top_data()`, `size_av1d_lb_se_left_ctrl()`, and `size_av1d_qp()`.

## Control Flow
There is no runtime control flow beyond pure inline arithmetic. Callers select a buffer type, then implementation files can combine fixed constants with these helpers to compute per-resolution sizes.

## Dependencies
The header assumes kernel helpers/macros such as `BIT`, `ALIGN`, `DIV_ROUND_UP`, `max`, `u32`, and `size_t`. It forward-declares `struct iris_inst` and depends on an Iris buffer-type enum defined elsewhere.

## Integration Points
This file integrates with Iris platform/version buffer sizing implementations. Its constants must match firmware expectations for codec-specific scratch, probability, display, metadata, line-buffer, slice-command, and ARP buffers.

## Risks
Many constants are hardware/firmware ABI values, so small arithmetic changes can underallocate DMA buffers. Duplicate definitions for several AV1 and line-buffer constants increase maintenance risk. Integer expressions are `u32`, so future larger resolutions or formats may need overflow review.

## Test/Build Signals
Build failures would expose missing type or macro dependencies. Runtime signals are firmware buffer requirement failures, decode startup failures, memory corruption, or resolution-specific failures, especially at 4K, AV1, and 10-bit UBWC boundaries.
