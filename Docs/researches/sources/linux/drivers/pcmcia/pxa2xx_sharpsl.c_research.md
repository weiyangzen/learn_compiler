# Research: sources/linux/drivers/pcmcia/pxa2xx_sharpsl.c

## Purpose
Provides Sharp SL-series board-specific PCMCIA/CF glue, primarily for PXA-based Zaurus systems using SCOOP companion chips, with a Collie SA1100 compatibility path.

## Important APIs/data structures
Defines `sharpsl_pcmcia_ops`, a `struct pcmcia_low_level` with hardware init, socket-state, configure, init, and suspend callbacks. It uses `platform_scoop_config`, `struct scoop_pcmcia_dev`, SCOOP registers, and `soc_pcmcia_socket` state.

## Control flow
Initialization reads platform SCOOP configuration, sets socket count, allocates a `"pxa2xx-pcmcia"` platform device, attaches low-level ops as platform data, and registers the device. Socket callbacks reset SCOOP state, assign card-detect/card IRQs, sample SCOOP status registers into `struct pcmcia_state`, and program power/reset/interrupt masks in SCOOP control registers. The Collie build path instead calls `sa11xx_drv_pcmcia_probe()` for one SA11xx socket when running on Collie.

## Dependencies
Depends on SCOOP hardware APIs, machine-type checks for Sharp boards, the SoC PCMCIA core, and either PXA2xx platform registration or SA11xx base support depending on configuration.

## Integration points
This file supplies board policy for `pxa2xx_base.c` via platform data. For Collie, it integrates with `sa11xx_base.c` as a legacy board initializer.

## Risks
Power controls are shared across SCOOP-managed sockets, so the code preserves voltage-sense and ready/reset state with `keep_vs` and `keep_rd`. Machine-specific branches for Spitz/Borzoi/Akita alter voltage bits and card-detect behavior, increasing regression risk.

## Test/build signals
Build depends on Sharp/PXA or Collie configuration and SCOOP support. Runtime signals include platform SCOOP config availability, platform device registration, correct IRQ assignment, and stable card detect/power transitions on the target machines.
