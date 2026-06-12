# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-regs.h

## Purpose

This header defines the i.MX8 ISI channel register map and bitfield helpers used by the ISI pipe, capture, and M2M channel-programming code. It is a low-level contract between driver logic and hardware registers.

## Important APIs/Data Structures

- `CHNL_CTRL` macros cover channel enable, clock enable, bypass, chaining, reset, MIPI VC ID, source type, and source input selection.
- `CHNL_IMG_CTRL` macros define output image format values, global alpha, deinterlace modes, decimation, crop, flip, YCbCr mode, CSC mode, and CSC bypass.
- `CHNL_OUT_BUF_CTRL`, `CHNL_OUT_BUF*_ADDR_*`, and extended-address macros define double-buffered output address programming.
- `CHNL_IMG_CFG`, `CHNL_SCL_IMG_CFG`, `CHNL_SCALE_FACTOR`, and `CHNL_SCALE_OFFSET` define frame size and scaler state.
- `CHNL_IER` and `CHNL_STS` define memory read, frame, AXI error, overflow, active-buffer, and overflow-byte status bits.
- `CHNL_MEM_RD_CTRL`, `CHNL_IN_BUF_ADDR`, and `CHNL_IN_BUF_PITCH` describe memory-input mode for M2M operation.

## Control Flow

- This file has no executable control flow; it supplies constants consumed by channel configuration helpers and IRQ handlers.
- Capture and M2M paths program `CHNL_CTRL`, `CHNL_IMG_CTRL`, size/scaler/crop registers, buffer addresses, and pitch registers before enabling a channel.
- IRQ handlers read and clear `CHNL_STS`, using status bits to identify frame boundaries, active ping-pong buffers, AXI write/read errors, and overflow classes.

## Dependencies

- Depends only on `<linux/bits.h>` for `BIT()` and `GENMASK()`.
- Its macros are included by ISI implementation files that perform `readl()`/`writel()` access through per-pipe register bases.

## Integration Points

- `imx8-isi-video.c` relies on `CHNL_STS_BUF1_ACTIVE`, `CHNL_STS_FRM_STRD`, and output-buffer address registers to manage ping-pong buffer completion.
- `imx8-isi-pipe.c` relies on status and interrupt masks to dispatch frame and error handling.
- `imx8-isi-m2m.c` indirectly uses memory-read and format constants through channel helper calls.

## Risks

- Incorrect bit masks or shifts silently corrupt hardware programming, especially for image format, crop/scale dimensions, and buffer-load control.
- The `CHNL_FLOW_CTRL_FC_NUMER(n)` macro shifts by zero while its mask covers bits 23:16; that deserves review wherever flow control is used.
- Format constants must match the hardware manual and V4L2 format table, or userspace-visible formats will produce wrong memory layouts.

## Test/Build Signals

- Build signal is broad: all ISI C files including this header should compile with no macro redefinition or missing-bit errors.
- Runtime validation comes from correct frame size, pixel format, scaling, crop, flip, alpha, and ping-pong buffer behavior.
- Error injection or stress tests should confirm the status masks report AXI and overflow classes through the pipe IRQ path.
