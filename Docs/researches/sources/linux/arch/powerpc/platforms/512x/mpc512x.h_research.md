# Research: sources/linux/arch/powerpc/platforms/512x/mpc512x.h

## Purpose
This header declares the shared MPC512x platform initialization and restart APIs used by board files and common platform code.

## Important APIs/Data Structures
It declares `mpc512x_init_IRQ()`, `mpc512x_init_early()`, `mpc512x_init()`, `mpc512x_setup_arch()`, `mpc5121_clk_init()`, `mpc512x_select_psc_compat()`, and `mpc512x_restart()`.

## Control Flow
The file contains no executable flow. It defines the public entry points that establish the standard 512x initialization order: early setup, arch setup, init, IRQ init, and restart.

## Dependencies
Depends on matching implementations in `mpc512x_shared.c` and `clock-commonclk.c`.

## Integration Points
Included by board files such as `mpc5121_ads.c`, `mpc512x_generic.c`, and `pdm360ng.c`, allowing those machine descriptors to reuse the common platform layer.

## Risks
This file encodes critical boot-time API boundaries. Any mismatch between declarations and implementations would fail at build or link time.

## Test/Build Signals
Successful compilation of all 512x board files is the main signal. There are no direct runtime behaviors from the header itself.
