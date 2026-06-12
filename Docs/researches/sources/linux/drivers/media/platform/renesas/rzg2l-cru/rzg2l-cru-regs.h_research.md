# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru-regs.h

## Purpose

`rzg2l-cru-regs.h` defines symbolic register indices and bit fields used by the RZ/G2L CRU core and video code. It abstracts common CRU registers through enum indices so different SoC register offset tables can be selected at runtime.

## Important APIs/Data Structures

- Bit macros cover CRU control, interrupt enables/status, reset, memory-bank addresses, memory-bank validity/status, AXI attributes, FIFO pointers, image stride, AXI stop/ack, image conversion enable/status, CSI virtual-channel selection, and output data mode.
- `enum rzg2l_cru_common_regs` names logical register slots such as `CRUnCTRL`, `AMnMBVALID`, `AMnFIFOPNTR`, `ICnEN`, `ICnMC`, and `ICnDMR`.
- `RZG2L_CRU_MAX_REG` sizes the per-SoC offset arrays in `rzg2l-core.c`.

## Control Flow

There is no runtime control flow in the header. At compile time, macros are consumed by register access wrappers in `rzg2l-video.c`. At runtime, the enum value indexes `cru->info->regs`, and the resulting offset is added to `cru->base`.

## Dependencies

The macros depend on kernel `BIT()` and `GENMASK()` conventions from included kernel headers in the C files. The enum depends on matching offset arrays in `rzg2l-core.c`; missing entries evaluate as zero and need careful handling where zero is also a valid offset.

## Integration Points

`rzg2l-video.c` uses these definitions to configure AXI memory banks, interrupts, FIFO draining, image conversion, virtual channels, stride, and stop/reset sequences. `rzg2l-core.c` uses the enum to populate RZ/G2L and RZ/G3E register layouts.

## Risks

The largest risk is confusing logical register indices with physical offsets. Incorrect bit shifts or masks could corrupt unrelated control fields. Because some hardware variants lack registers such as `ICnSVC`, callers must test register availability carefully instead of blindly writing every enum slot.

## Test/Build Signals

Build signals are absence of undefined register or bit names in CRU C files. Runtime signals include correct interrupt enable/status clearing, valid memory-bank address programming, FIFO-empty detection, AXI stop acknowledgement, and successful image-converter start/stop across both register maps.
