# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpuconfig.h

## Purpose
This header centralizes product codes, default/min/max frame dimensions, timeout values, command queue depths, common-memory sizes, and AXI configuration constants for the Wave5 VPU driver.

## Important APIs/Data Structures
There are no functions or structs. Important macros include product identifiers such as `WAVE515_CODE`, `WAVE521_CODE`, and `WAVE521C_CODE`; `PRODUCT_CODE_W_SERIES(x)`; work-buffer sizes; `MAX_NUM_INSTANCE`; default and bounded encoder/decoder dimensions; encoder/decoder step widths and heights; `VPU_ENC_TIMEOUT`, `VPU_DEC_TIMEOUT`, and `VPU_DEC_STOP_TIMEOUT`; command queue depths; and common-memory size calculations.

## Control Flow
The only logic-like construct is `PRODUCT_CODE_W_SERIES(x)`, a statement-expression macro that classifies supported product codes. Other values shape control flow in caller files by constraining format negotiation, timeout waits, firmware queue sizing, and instance allocation.

## Dependencies
This header is consumed by `wave5-vpu.h`, `wave5-vpuapi.h`, `wave5-vpu.c`, and `wave5-vpu-enc.c`. It assumes kernel helper macros such as `ALIGN` or bit operations are available indirectly where related formulas are used.

## Integration Points
`wave5-vpu-enc.c` uses encoder dimension and step macros for `enc_frmsize` and default formats, and timeout macros for sequence/frame waits. `wave5-vpu.c` uses product code constants and SRAM sizing via match data. `wave5-vpuapi.c` uses `MAX_NUM_INSTANCE`, queue depths, and retry/size constraints indirectly through related headers.

## Risks
These constants define driver ABI-visible limits through V4L2 format enumeration. Incorrect min/max or step values can cause userspace to negotiate buffers the firmware cannot process. Timeout values are large enough for long firmware operations but can delay failure detection. Product-code classification must stay aligned with firmware/back-end support.

## Test/Build Signals
Build success verifies macro syntax and include compatibility. Runtime signals include correct format enumeration for encoder/decoder nodes, accepted default formats, no firmware timeout under normal workloads, and rejection of unsupported instance counts or invalid dimensions.
