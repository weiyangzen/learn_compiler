# Research: sources/linux/arch/arm/mach-versatile/versatile.c

## Purpose
- Registers the Versatile PB DT machine and performs its mapping, PCI/MMC setup, and auxiliary-data population.
- The main implementation entry points in this file are `mmc_status, versatile_map_io, versatile_init_early, versatile_dt_pci_init, versatile_dt_init`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,versatile-ab, arm,versatile-pb`.

## Important APIs/Data Structures
- Key C-visible routines are `mmc_status, versatile_map_io, versatile_init_early, versatile_dt_pci_init, versatile_dt_init`.
- Important structures or typed globals include `amba_device, mmci_platform_data, of_dev_auxdata, map_desc, device_node, property`.
- Important constants/macros include `IO_ADDRESS(x), __io_address(n), VERSATILE_SYS_PCICTL_OFFSET, VERSATILE_SYS_MCI_OFFSET, VERSATILE_MMCI0_BASE, VERSATILE_MMCI1_BASE, VERSATILE_SCTL_BASE, VERSATILE_REFCLK, and 5 more`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.map_io		= versatile_map_io, .init_early	= versatile_init_early, .init_machine	= versatile_dt_init, .dt_compat	= versatile_dt_match` for the ARM machine lifecycle.
- The implementation is organized around `mmc_status` and then fans out into `versatile_map_io, versatile_init_early, versatile_dt_pci_init, versatile_dt_init` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `arm,versatile-ab, arm,versatile-pb`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/init.h, linux/io.h, linux/of.h, linux/of_address.h, linux/of_irq.h, linux/of_platform.h, linux/slab.h, linux/amba/bus.h, and 4 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(VERSATILE_PB, "ARM-Versatile (Device Tree Support)")`, DT matching against `arm,versatile-ab, arm,versatile-pb`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
