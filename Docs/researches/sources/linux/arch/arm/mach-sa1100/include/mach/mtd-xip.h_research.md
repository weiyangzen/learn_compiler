# Research: sources/linux/arch/arm/mach-sa1100/include/mach/mtd-xip.h

## Purpose
This header supplies SA1100-specific helper macros for MTD execute-in-place support. It lets generic XIP code ask whether interrupts are pending and sample elapsed time using the OS timer counter.

## Important APIs/Data Structures
The API surface is tiny: `xip_irqpending()`, `xip_currtime()`, and `xip_elapsed_since(x)`. `xip_irqpending()` combines `ICIP` and `ICMR`, while the time helpers derive microsecond-ish elapsed time from `OSCR`.

## Control Flow
There is no local control flow. Generic MTD XIP logic calls these macros to decide whether it is safe to stay in long polling loops and to bound how long an XIP operation has been running.

## Dependencies
The header depends on `mach/hardware.h` for register macros and on `linux/mtd/xip.h` including it in the right context. The timing conversion assumes the SA1100 timer frequency noted in the comment.

## Integration Points
Its direct integration is with MTD XIP code, not with board code. Within this subset it complements the flash registration in `jornada720.c` by providing architecture hooks that generic flash/XIP logic could use on SA1100 systems.

## Risks
The elapsed-time conversion is approximate by design, so users must treat it as a coarse timer. Any mismatch between real timer frequency and the assumed divisor would distort timeout decisions.

## Test/Build Signals
Build success means the generic XIP layer can include the header without missing register definitions. Runtime signals would be stable timeout behavior and interrupt responsiveness during XIP flash operations.
