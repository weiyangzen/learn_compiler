# Research: sources/linux/drivers/media/platform/nxp/dw100/dw100_regs.h

## Purpose

This header defines the DW100 dewarper register map and bitfield helpers used by `dw100.c` to program formats, DMA addresses, LUT dimensions, crop/scale, swap controls, interrupts, and bus control.

## Important APIs/Data Structures

- `DW100_DEWARP_CTRL` fields enable the engine, start a frame, request soft reset, select input/output YUV format, choose prefetch mode, and set prefetch threshold.
- `DW100_MAP_LUT_ADDR` and `DW100_MAP_LUT_SIZE` encode the vertex map DMA address and width/height.
- Source and destination image registers define Y/UV base addresses, dimensions, strides, and destination plane sizes.
- `DW100_SWAP_CONTROL_*` macros describe byte/short/word/long swapping for source and destination planes.
- `DW100_INTERRUPT_STATUS_*` fields encode frame-done, error, enable, busy, and write-one-to-clear interrupt bits.
- `DW100_BUS_CTRL_AXI_MASTER_ENABLE` gates the hardware bus master.

## Control Flow

The header has no executable flow. Its macros are consumed in the DW100 runtime path: reset initializes `DEWARP_CTRL`, `device_run` programs source/destination/map registers and starts the engine, and IRQ handlers read/clear `INTERRUPT_STATUS`.

## Dependencies

The macros rely on common kernel bit helpers such as `BIT()` and `GENMASK()`, included by the C file before this header. They encode hardware ABI details and therefore depend on the DW100 register layout remaining stable for the supported compatible.

## Integration Points

`dw100.c` is the only listed consumer. The address encoding macros shift DMA addresses by four bits, matching the driver's 16-byte alignment assumptions for image buffers and LUT memory.

## Risks

Incorrect masks or shifts directly corrupt MMIO programming. Address helpers drop low address bits, so callers must provide properly aligned DMA addresses. Interrupt helpers distinguish raw status, error status, enable bits, and clear bits in the same register; mixing those fields can lose interrupts or leave errors latched.

## Test/Build Signals

Build signals are successful compilation of `dw100.c` using all macros. Runtime signals include `dump_regs` showing expected register values after a frame, frame-done interrupts being cleared, and source/destination formats matching the negotiated V4L2 fourccs.
