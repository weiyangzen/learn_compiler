# Research: sources/linux/arch/powerpc/platforms/512x/Makefile

## Purpose
Kbuild manifest for Freescale MPC512x platform support.

## Important APIs/Data Structures
- Unconditional shared object: `mpc512x_shared.o`.
- Conditional objects: `clock-commonclk.o`, `mpc5121_ads.o`, `mpc5121_ads_cpld.o`, `mpc512x_generic.o`, `mpc512x_lpbfifo.o`, `pdm360ng.o`.

## Control Flow
- Make selects objects purely from `CONFIG_*` values.
- Shared code is always built once `platforms/512x` is enabled.
- Board and driver objects appear only for their matching symbols.

## Dependencies
- Consumes symbols declared in `platforms/512x/Kconfig`.
- Feeds kernel kbuild and final link ordering.

## Integration Points
- Maps MPC512x configuration choices to the actual platform implementation files that will be compiled.

## Risks
- Omission or mis-gating of a shared object would affect all MPC512x boards.
- The file assumes `clock-commonclk.o` is controlled by `CONFIG_COMMON_CLK`, not only by the base MPC512x symbol.

## Test/Build Signals
- Build signal is the expected object list for a chosen MPC512x board configuration.
- Runtime signal is successful platform bring-up with the board-specific object actually linked.
