# Research: sources/linux/drivers/iio/adc/stm32-dfsdm-core.c

## Purpose
This file implements the common STM32 DFSDM platform core. It owns MMIO/regmap setup, clock and runtime-PM control, hardware identification, allocation of shared channel/filter resource arrays, child-device population, and exported global start/stop helpers used by DFSDM ADC/audio children.

## Important APIs/Data Structures
- `struct stm32_dfsdm_dev_data` describes compatible-specific register layout and either fixed resource counts or an IP identification value.
- `struct dfsdm_priv` wraps the exported `struct stm32_dfsdm` with platform device, clocks, SPI clock divider, and active-channel reference count.
- `stm32_dfsdm_start_dfsdm()` and `stm32_dfsdm_stop_dfsdm()` are exported to child drivers and reference-count global DFSDM enable, SPI CLKOUT programming, and runtime PM.
- `stm32h7_dfsdm_regmap_cfg` and `stm32mp1_dfsdm_regmap_cfg` define register ranges and volatile filter registers for the two hardware layouts.

## Control Flow
Probe allocates `dfsdm_priv`, parses the DT node and clocks, maps registers, creates a clocked MMIO regmap, identifies resource counts, allocates `fl_list` and `ch_list`, prepares clocks, enables runtime PM, and calls `of_platform_populate()` so ADC/DMIC child devices can bind.

`stm32_dfsdm_parse_of()` maps the register resource, gets the mandatory `dfsdm` clock and optional `audio` clock, and optionally computes a legal SPI CLKOUT divider from `spi-max-frequency`. `stm32_dfsdm_probe_identification()` either uses fixed H7 counts or validates STM32MP1 IPID/HWCFGR/VERR registers and checks that the child count does not exceed hardware filters.

Global start increments `n_active_ch`; the first user resumes runtime PM, selects the clock source, programs CKOUTDIV, and sets DFSDMEN. Global stop decrements the count; the last user clears DFSDMEN and CKOUTDIV and puts runtime PM.

## Dependencies
- Uses the register definitions and shared state from `stm32-dfsdm.h`.
- Depends on platform device, OF population, regmap MMIO clock helpers, `dfsdm` and optional `audio` clocks, pinctrl sleep/default states, and runtime PM.

## Integration Points
- Child ADC/audio platform devices get the common `struct stm32_dfsdm` through `platform_set_drvdata()`.
- The regmap is initialized through `devm_regmap_init_mmio_clk()`, so clock preparation and PM paths must balance that helper's clock handling.
- System suspend forces runtime suspend, unprepares the peripheral clock for the regmap helper balance, and selects pinctrl sleep state; resume reverses the sequence.

## Risks
- `stm32_dfsdm_stop_dfsdm()` returns immediately on register write failure after decrementing the active count, which can leave PM or CLKOUT state partially active if hardware access fails.
- SPI master clock frequency depends on DT `spi-max-frequency` and available clock rates; bad values reject probe or produce an explicitly warned approximation.
- The volatile-reg mask logic depends on filter register spacing and `DFSDM_FILTER_REG_MASK`; new register layouts would need matching updates.
- Child-node counting for STM32MP1 only counts compatible strings containing `dfsdm`, so unusual child nodes must not affect the hardware filter limit check.

## Test/Build Signals
- Build tests should include both `st,stm32h7-dfsdm` and `st,stm32mp1-dfsdm` compatibles with regmap, PM, pinctrl, and OF platform support.
- Runtime tests should verify child device creation, direct and buffered child conversions, first-user/last-user start-stop reference counting, SPI clock output programming, and suspend/resume with and without active child users.
