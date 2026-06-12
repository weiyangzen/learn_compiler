# Research: sources/linux/drivers/iio/adc/stm32-adc-core.c

## Purpose

This file implements the STM32 ADC common/core platform driver. It owns resources shared by ADC instances: common register mapping, analog and bus clocks, regulators, analog switch supplies, common IRQ demultiplexing, variant identification, runtime PM, and population of child ADC devices.

## Important APIs and Data Structures

- `struct stm32_adc_priv_cfg` is the compatible-specific core configuration: common register layout, clock selector, maximum clock rate, optional IP ID, syscfg capability flags, IRQ count, and ADC count.
- `struct stm32_adc_priv` stores shared IRQs, IRQ domain, clocks, regulators, syscfg, common data, and low-power CCR backup.
- `struct stm32_adc_common_regs` describes common status/control registers and per-ADC EOC/OVR masks.
- `stm32f4_adc_clk_sel()` and `stm32h7_adc_clk_sel()` program common ADC clock selection.
- `stm32_adc_irq_handler()` demultiplexes common IRQ status into child IRQ-domain mappings.

## Control Flow

Probe validates OF, allocates private data, maps common registers, gets `vdda`, `vref`, optional `adc` and `bus` clocks, probes optional syscfg/booster/vdd analog-switch supplies, enables runtime PM, starts shared hardware, optionally verifies STM32MP IP identity and child count, reads `vref`, selects the ADC clock, creates the IRQ domain and chained handlers, then populates child ADC platform devices. Runtime suspend backs up CCR, disables clocks and regulators, and turns off analog switch supply selection; runtime resume restores supplies, clocks, and CCR. Remove depopulates children, tears down IRQ routing, stops hardware, and disables PM.

## Dependencies

The driver depends on platform resources, OF child population, regulators, clocks, PM runtime, syscon/regmap, IRQ domains, chained IRQ handling, and the shared definitions in `stm32-adc-core.h`. STM32MP variants depend on hardware identification registers in the common block.

## Integration Points

OF compatibles are `st,stm32f4-adc-core`, `st,stm32h7-adc-core`, `st,stm32mp1-adc-core`, and `st,stm32mp13-adc-core`. Child ADC nodes are populated after common resources are online and receive logical IRQs through the created IRQ domain. Supplies include mandatory `vdda` and `vref`, and optional `booster` and `vdd`; optional `st,syscfg` controls analog switch supply on MP1-class systems. `st,max-clk-rate-hz` can reduce the variant maximum ADC clock.

## Risks

Clock selection depends on clock rates and duty-cycle checks; invalid clocks fail probe. Common IRQ demux must distinguish DMA-cleared EOC from IRQ-handled EOC by checking EOCIE, or child handlers can see spurious interrupts. Analog switch supply selection depends on regulator voltages and syscfg availability. Runtime suspend loses some common-register state, so CCR backup/restore is critical. Child count validation only applies to variants with IP identification.

## Test and Build Signals

Build with CLK, REGULATOR, IRQ_DOMAIN, OF_PLATFORM, PM runtime, MFD syscon, and STM32 ADC child support. Runtime tests should cover all compatible configs, single versus multiple IRQ lines, IRQ-domain mapping, child population/depopulation, clock selector failure paths, optional booster/vdd/syscfg supply choices, runtime autosuspend/resume, and STM32MP IP/version mismatch handling.
