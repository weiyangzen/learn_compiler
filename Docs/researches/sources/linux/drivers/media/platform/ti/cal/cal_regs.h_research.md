# Research: sources/linux/drivers/media/platform/ti/cal/cal_regs.h

## Purpose
This header is the CAL hardware register map. It provides register offsets, register-array address macros, field masks, and enumerated field values used to program the high-level CAL block, CSI-2 PHY/contexts, pixel processor, read/write DMA, bypass path, and CAMERARX control registers.

## Important APIs/Data Structures
There are no C structs in this file; the primary API is macro definitions. Important groups include top-level CAL registers (`CAL_HL_REVISION`, `CAL_HL_HWINFO`, IRQ status/enable registers), write DMA registers (`CAL_WR_DMA_CTRL()`, `CAL_WR_DMA_ADDR()`, `CAL_WR_DMA_OFST()`, `CAL_WR_DMA_XSIZE()`), CSI-2 context/status registers (`CAL_CSI2_CTX()`, `CAL_CSI2_STATUS()`), pixel processor register and fields (`CAL_PIX_PROC()`, extract/pack/DPCM masks), and CAMERARX PHY/control-module offsets. `DRA72_CAL_PRE_ES2_LDO_DISABLE` is a SoC quirk flag consumed by platform data.

## Control Flow
The header has no execution flow. It shapes the control flow in `cal.c`: context start writes CSI-2 fields, pixel processor fields, and WDMA fields; IRQ handling reads and clears the high-level IRQ status and CSI-2 error status registers; runtime/probe paths read hardware information and revision fields.

## Dependencies
The macros depend on Linux `BIT()` and `GENMASK()` conventions through users that include bitfield support. Register consumers use `FIELD_GET()` or local `cal_set_field()`/`cal_write_field()` helpers from `cal.h` to apply the masks.

## Integration Points
`cal.c` includes this file directly for all hardware programming. `cal.h` exposes generic register helpers that operate on these offsets and masks. The register definitions provide the ABI boundary to CAL hardware, so any SoC-specific behavior in `struct cal_data` must be compatible with these fields.

## Risks
Incorrect mask or offset values can silently misprogram DMA, CSI-2 filtering, or pixel packing. Several fields are expressed in hardware units rather than bytes or pixels, such as WDMA XSIZE in 64-bit units and offsets in 16-byte units; callers must convert carefully. Register-array macros depend on valid context and PHY indices.

## Test/Build Signals
Build signals are successful inclusion with CAL sources and no undefined register/mask names. Runtime signals include correctly reported revision/hardware info, valid DMA addresses and strides, successful frame capture, and absence of CSI-2 complex I/O or virtual-channel error interrupts.
