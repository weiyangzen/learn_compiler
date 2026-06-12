# Research: sources/linux/drivers/video/fbdev/i740_reg.h

## Purpose
This header defines Intel740 VGA, extended VGA, multimedia, FIFO, interrupt, and BitBLT register offsets and bit masks used by `i740fb.c`.

## Important APIs/data structures
- VGA alias macros (`SRX`, `GRX`, `ARX`, `XRX`, `MRX`) define indexed register ports.
- CRTC extension registers cover high bits of timing, start address, interlace, and offset.
- Extended registers define IO control, address mapping, display control, DRAM type/timing, DPMS, pixel pipeline configuration, cursor control, PLL, and multimedia overlay controls.
- FIFO and BitBLT macros describe MMIO command/status and blitter register fields.
- There are no functions or structs; the file is a register contract.

## Control flow
This header has no runtime flow. `i740fb.c` uses the constants while decoding fbdev modes, programming VGA sequencer/CRTC/graphics/attribute registers, setting pixel pipeline format, configuring clocks, setting DPMS, probing DDC lines, and computing panning start addresses.

## Dependencies
The header relies on `<video/vga.h>` definitions being available in includers for base VGA register names. It is otherwise self-contained.

## Integration points
The constants form the integration boundary between fbdev mode/palette/blank callbacks and Intel740 hardware. DDC code uses `REG_DDC_DRIVE`, `REG_DDC_STATE`, `DDC_SCL`, and `DDC_SDA` values from this register space via local definitions in `i740fb.c`.

## Risks
Incorrect masks can corrupt VGA timing, memory mapping, pixel format, DRAM refresh, or DPMS state. Some BitBLT capabilities are defined even though the visible `i740fb.c` path declares no acceleration, so future acceleration code must validate hardware support.

## Test/build signals
Compilation of `i740fb.c` validates symbol availability. Runtime signals are correct mode timings, pixel formats, DDC bit-banging, DPMS blanking, and panning, all of which depend on these offsets matching the Intel740 register map.
