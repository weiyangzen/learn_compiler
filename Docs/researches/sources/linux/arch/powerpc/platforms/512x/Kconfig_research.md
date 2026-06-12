# Research: sources/linux/arch/powerpc/platforms/512x/Kconfig

## Purpose
Defines Kconfig options for Freescale MPC512x-based boards and one local-bus FIFO driver.

## Important APIs/Data Structures
- Base architecture symbol `PPC_MPC512x`.
- Board symbols `MPC5121_ADS`, `MPC512x_GENERIC`, `PDM360NG`.
- Driver symbol `MPC512x_LPBFIFO`.
- `select` chains for `COMMON_CLK`, `FSL_SOC`, `IPIC`, `HAVE_PCI`, and USB endianness settings.

## Control Flow
- No runtime control flow.
- Dependency and `select` relationships determine which MPC512x platform and driver objects are built and which shared subsystems are forced on.

## Dependencies
- Depends on `PPC_BOOK3S_32` and related Freescale subsystem symbols.
- Consumed by the MPC512x platform Makefile and higher-level architecture menus.

## Integration Points
- Governs inclusion of all code in `platforms/512x`.
- Encodes the split between generic simple-board support and dedicated board files.

## Risks
- Mis-specified `select`s can silently change SoC-wide configuration, especially PCI and USB behavior.
- LocalPlus FIFO driver support depends on DMA being enabled separately.

## Test/Build Signals
- Build signal is whether choosing these symbols pulls in the expected platform objects.
- Runtime signals are platform boot and peripheral bring-up consistent with the selected board symbol.
