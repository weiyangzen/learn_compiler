# Research: sources/linux/drivers/mfd/exynos-lpass.c

## Purpose
This file is the Samsung Exynos Low Power Audio Subsystem MFD driver. It maps the LPASS top SFR region, exposes it through regmap, enables and disables LPASS clocks/interrupts/resets, handles runtime/system power management, and populates child devices from the device tree.

## Important APIs/Data Structures
- `struct exynos_lpass` stores the top regmap and `sfr0_ctrl` clock.
- `exynos_lpass_reg_conf` defines a 32-bit MMIO regmap with 4-byte stride.
- `exynos_lpass_core_sw_reset()` toggles selected LPASS reset bits.
- `exynos_lpass_enable()` and `exynos_lpass_disable()` manage the LPASS clock, interrupt masks, and reset sequencing.
- `lpass_pm_ops` wires runtime PM and late system sleep callbacks.

## Control Flow
Probe allocates state, maps the top SFR resource, gets the SFR clock, creates the MMIO regmap, marks runtime PM active, enables LPASS, registers a cleanup action, and populates child devices from OF. Runtime suspend masks interrupts and disables the clock; runtime resume reenables clock, unmasks selected interrupts, and resets I2S, DMA, memory, and UART blocks.

## Dependencies
- Platform device resources, clock framework, MMIO regmap, runtime PM, OF platform population, and Exynos PMU register headers.

## Integration Points
- Device tree compatible `samsung,exynos5433-lpass`.
- Child IP blocks such as I2S, DMA, and UART are created from child nodes.
- Runtime PM controls the parent top-level subsystem around child use.

## Risks
- Reset and interrupt mask values are hard-coded for the supported LPASS generation.
- `clk_prepare_enable()` return value is not checked in `exynos_lpass_enable()`, so clock failures may surface later.
- Child devices depend on parent runtime PM sequencing to keep LPASS registers accessible.

## Test/Build Signals
- Build signal is the platform driver named `exynos-lpass`.
- Runtime probe should populate OF children without LPASS regmap initialization errors.
- Audio playback/capture, UART child operation, and runtime suspend/resume cycles validate integration.
