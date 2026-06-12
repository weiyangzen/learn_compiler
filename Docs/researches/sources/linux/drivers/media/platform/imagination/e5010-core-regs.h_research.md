# Research: sources/linux/drivers/media/platform/imagination/e5010-core-regs.h

## Purpose
This header is the E5010/Jasper core register map. It defines offsets, masks, and shifts for identification, interrupts, clock/reset control, input/output configuration, quantization tables, CRC control, and core register block size.

## Important APIs/Data Structures
There are no functions or structs. Important groups include `JASPER_CORE_ID_*`, `JASPER_CORE_REV_*`, interrupt mask/status/clear fields, `JASPER_CLK_CONTROL_*`, `JASPER_RESET_*`, `JASPER_CORE_CTRL_*`, `JASPER_STATUS_*`, input control fields for source/subsampling/chroma order/stride, image size fields, input/output base and size registers, luma and chroma quantization table offsets, and CRC output registers.

## Control Flow
The header has no executable flow. Its constants are consumed by `e5010-jpeg-enc-hw.c`, where helper functions read, write, and modify hardware fields, often after waiting for the core not to be busy.

## Dependencies
It is included by `e5010-jpeg-enc-hw.h`. The constants assume 32-bit MMIO register access through `readl()`/`writel()` in the hardware helper.

## Integration Points
The V4L2 driver indirectly uses these constants through wrappers such as `e5010_hw_set_input_luma_addr()`, `e5010_hw_set_horizontal_size()`, `e5010_hw_set_qpvalue()`, and `e5010_hw_encode_start()`. Quantization table offsets are also used directly by `e5010-jpeg-enc.c` when loading QP tables.

## Risks
Incorrect masks or shifts can corrupt unrelated register bits. The many quantization table field definitions are repetitive, increasing maintenance risk. Address fields require alignment assumptions that the helper layer must honor when passing DMA addresses.

## Test/Build Signals
Compile success verifies symbol availability. Runtime signals include successful device init, correct interrupt status detection and clearing, accepted input/output dimensions, and encoded JPEG output with expected quantization behavior.
