# Research: sources/linux/drivers/iio/dac/stm32-dac-core.c

## Purpose
This file implements the STM32 DAC core platform driver. It owns shared hardware resources for STM32 DAC instances, including the MMIO regmap, peripheral clock, reference regulator, optional reset, high-frequency selection, runtime PM, and child device population.

## Important APIs/Data Structures
`struct stm32_dac_priv` stores the shared `pclk`, `vref`, and embedded `struct stm32_dac_common`. `struct stm32_dac_common` is defined in the local header and is passed to child channel drivers through parent driver data. `struct stm32_dac_cfg` describes variant-specific support for H7 `HFSEL`.

## Control Flow
Probe allocates private data, maps the MMIO resource, initializes a clock-aware MMIO regmap, gets `pclk` and `vref`, enables runtime PM, starts hardware by enabling regulator and clock, reads reference voltage into `common.vref_mv`, optionally pulses reset, configures `HFSEL` when the clock exceeds 80 MHz on supported variants, populates child platform devices from device tree, and drops runtime PM usage. Remove depopulates children and shuts down hardware/PM. Runtime suspend disables clock/regulator; runtime resume re-enables them. System resume restores `HFSEL` if needed before force-resuming runtime PM.

## Dependencies
The driver depends on platform resources, regmap MMIO with clock support, clocks, regulators, optional reset controls, OF child population, runtime PM, and the local `stm32-dac-core.h` interface.

## Integration Points
OF compatibles are `st,stm32f4-dac-core` and `st,stm32h7-dac-core`. Child DAC channel drivers bind after `of_platform_populate()` and retrieve `stm32_dac_common` from the parent. The core supplies shared `regmap`, `vref_mv`, and `hfsel` to those children.

## Risks
Child devices depend on the parent runtime-PM state and shared regmap. Failure after hardware start must stop regulator/clock and unwind PM correctly. `HFSEL` must be restored after low-power states. Incorrect clock names or missing `vref` prevent probe. The core does not itself expose IIO channels; it must be paired with child nodes.

## Test/Build Signals
The file registers with `module_platform_driver(stm32_dac_driver)`. Probe signals include MMIO/regmap, `pclk`, `vref`, regulator voltage, reset, HFSEL update, and child population errors. Runtime validation should cover F4/H7 compatibles, autosuspend interactions with children, system suspend/resume, and cleanup through remove.
