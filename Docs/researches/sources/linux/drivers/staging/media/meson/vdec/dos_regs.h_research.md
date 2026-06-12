# Research: sources/linux/drivers/staging/media/meson/vdec/dos_regs.h

## Purpose
This header defines register offsets and bit masks for the Amlogic DOS/VDEC_1 hardware block used by the Meson video decoder driver.

## Important APIs/Data Structures
- Mailbox and interrupt registers include `ASSIST_MBOX1_CLR_REG`, `ASSIST_MBOX1_MASK`, and `VDEC_ASSIST_AMR1_INT8`.
- Microcontroller/firmware control registers include `MPSR`, `MCPU_INTR_MSK`, `CPSR`, `IMEM_DMA_*`, and `LMEM_DMA_CTRL`.
- Decode/control registers cover motion compensation, picture DC, canvas address, MPEG registers, parser/VIFIFO, reset, clock, memory power, and MCRCC stall controls.
- Scratch registers `AV_SCRATCH_0` through `AV_SCRATCH_L` form the firmware communication ABI used by codec files.
- VIFIFO bit masks define fill, empty, manual, and counter behavior.

## Control Flow
The header has no executable flow. Its constants are consumed by register helper calls to program hardware and interpret firmware mailbox state.

## Dependencies
It depends on common Linux bit macros such as `BIT()` being available through including C files. It is included by codec, VDEC_1, and ESParser source files.

## Integration Points
`codec_h264.c`, `codec_mpeg12.c`, `vdec_1.c`, `esparser.c`, and helper code use these offsets with `amvdec_read_dos()`/`amvdec_write_dos()`. The scratch register definitions are part of the implicit firmware ABI for VDEC_1 codecs.

## Risks
Incorrect offsets or bit definitions can hang firmware DMA, break FIFO accounting, mis-handle interrupts, or corrupt decoded-output canvas programming. Because the header is shared, changing a scratch alias may affect several codecs with different firmware protocols.

## Test/Build Signals
Build signals are successful inclusion with no duplicate/missing macro references. Runtime signals include firmware loading through IMEM DMA, VIFIFO fill/level behavior, mailbox interrupts, and codec scratch-register protocols working across MPEG and H.264 streams.
