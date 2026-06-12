# Research: sources/linux/arch/powerpc/platforms/8xx/mpc8xx.h

## Purpose
This header is the local contract file for `sources/linux/arch/powerpc/platforms/8xx/mpc8xx.h`. It centralizes shared declarations, config-dependent inline stubs, or board-control macros so the corresponding platform C files can call into common helpers without duplicating definitions; the surfaced interface is centered on `mpc8xx_restart`, `mpc8xx_calibrate_decr`, `mpc8xx_set_rtc_time`, `mpc8xx_get_rtc_time`, `mpc8xx_get_irq`.

## Important APIs/Data Structures
Primary callable declarations are `mpc8xx_restart`, `mpc8xx_calibrate_decr`, `mpc8xx_set_rtc_time`, `mpc8xx_get_rtc_time`, `mpc8xx_get_irq`.

## Control Flow
There is no runtime control flow in the header itself. The main flow impact comes from which macros expand, which extern declarations are consumed by C files, and whether config-gated inline stubs short-circuit optional functionality at compile time.

## Dependencies


## Integration Points
The header integrates by being included from nearby platform C files and by exposing a minimal family-local API or bitfield vocabulary.

## Risks
Most risk is indirect: if declarations, config stubs, or bit definitions drift away from their implementations, callers may compile successfully but exercise the wrong hardware path or silently drop optional functionality.

## Test/Build Signals
There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
