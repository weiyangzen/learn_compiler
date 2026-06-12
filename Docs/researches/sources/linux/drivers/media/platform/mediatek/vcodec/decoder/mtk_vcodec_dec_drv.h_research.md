# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.h

## Purpose
`mtk_vcodec_dec_drv.h` defines decoder platform data, context state, device state, hardware architecture/capability flags, and helper macros for the MediaTek decoder driver.

## Important APIs/Data Structures
- Chip, format capability, hardware count, and hardware architecture enums classify supported SoCs and decode features.
- `struct vdec_pic_info` stores visible/coded dimensions, framebuffer sizes, and capture fourcc.
- `struct mtk_vcodec_dec_pdata` contains all API/SoC-specific callbacks, formats, defaults, hardware architecture, and stateless/subdevice flags.
- `struct mtk_vcodec_dec_request` wraps media requests for manual completion/refcounting.
- `struct mtk_vcodec_dec_ctx` stores one decoder instance, V4L2 file handle, M2M context, queue data, codec interface handles, interrupt wait state, controls, work item, colorspace, counters, message queue, VPU instance, and 10-bit state.
- `struct mtk_vcodec_dec_dev` stores global device, V4L2/media/video devices, register bases, firmware, locks, workqueues, subdevices, racing info, debugfs, and chip name.

## Control Flow
Platform probe fills `mtk_vcodec_dec_dev`; file open allocates and initializes `mtk_vcodec_dec_ctx`; pdata callbacks select stateful or stateless behavior. IRQ handlers use `wake_up_dec_ctx()` and logging macros from this header.

## Dependencies
It depends on common driver/debugfs/firmware/util headers and decoder message queues. It also pulls in V4L2 and media request types through included common headers.

## Integration Points
This header is the central decoder contract between the platform driver, common V4L2 implementation, stateful/stateless policy files, PM, hardware subdevices, debugfs, and firmware interface code.

## Risks
Many paths assume `ctx->type` is the first field for generic helpers. Pdata must be internally consistent: stateless flag, media ops, vb2 ops, formats, and worker must match each other and the hardware architecture.

## Test/Build Signals
Build success validates structure availability across all decoder objects. Runtime signals are correct context IDs, list management, interrupt wakeups per hardware ID, and pdata-specific decode behavior selected by OF match.
