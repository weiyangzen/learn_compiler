# Research: sources/linux/arch/powerpc/platforms/52xx/mpc5200_simple.c

## Purpose
This file is the generic machine port for simple MPC5200 boards that do not require custom board code beyond common device mapping and XLB setup.

## Important APIs/Data Structures
The key data is the `board[]` compatibility list and the `define_machine(mpc5200_simple_platform)` descriptor. The only setup helper is `mpc5200_simple_setup_arch()`.

## Control Flow
Architecture setup reports progress, maps common devices, and configures the XLB arbiter. All other machine-level hooks are delegated to generic MPC52xx helpers for PCI, OF population, PIC init, IRQ retrieval, and restart.

## Dependencies
Depends on the common MPC52xx platform layer and on DT compatibility matching for the listed boards.

## Integration Points
Selected by `CONFIG_PPC_MPC5200_SIMPLE` and used for boards such as `intercontrol,digsy-mtc`, `phytec,pcm030`, and `tqc,tqm5200`.

## Risks
The generic path assumes firmware already set up GPIO and CDM state correctly and that any watchdog-described GPT can safely reset the board. Boards needing quirks must not rely on this entry.

## Test/Build Signals
Build signals are the machine descriptor and shared symbol linkage. Runtime selection is based on the listed compatible strings.
