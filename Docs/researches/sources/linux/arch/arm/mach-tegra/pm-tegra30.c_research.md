# Research: sources/linux/arch/arm/mach-tegra/pm-tegra30.c

## Purpose
- Provides Tegra30/Tegra114/Tegra124-specific hooks that fill LP1 IRAM state and choose the Tegra30 core-sleep helper.
- The main implementation entry points in this file are `tegra30_lp1_iram_hook, tegra30_sleep_core_init`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `tegra30_lp1_iram_hook, tegra30_sleep_core_init`.

## Control Flow
- The implementation is organized around `tegra30_lp1_iram_hook` and then fans out into `tegra30_sleep_core_init` as initialization or state transitions continue.

## Dependencies
- Direct header dependencies include `linux/kernel.h, pm.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `pm.h`.

## Integration Points
- It also shares state or declarations with sibling files through `pm.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
