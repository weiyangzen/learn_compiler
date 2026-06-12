# Research: sources/linux/drivers/iio/adc/stm32-adc-core.h

## Purpose

This header provides shared register definitions and common data for the STM32 ADC core and per-instance IIO driver. It is the hardware contract used by `stm32-adc-core.c` and `stm32-adc.c` for F4, H7, MP1, and MP13 ADC variants.

## Important APIs and Data Structures

- Register offset macros define STM32F4 ADC instance and common registers, STM32H7/MP1/MP13 ADC registers, option registers, and identification registers.
- Bit and field macros define EOC/OVR flags, interrupt enables, trigger selection, resolution fields, DMA management, calibration bits, oversampling fields, common clock fields, internal-channel enable bits, and MP1/MP13 identification fields.
- `enum stm32h7_adc_dmngt` describes H7 data-management modes: data register only, DMA one-shot, DFSDM, and DMA circular.
- `struct stm32_adc_common` shares base address, physical base, ADC clock rate, VREF in millivolts, and a spinlock for common registers.
- Constants such as `STM32_ADC_MAX_ADCS`, `STM32_ADC_OFFSET`, and IP ID values coordinate core and child drivers.

## Control Flow

This header has no executable control flow. Its definitions are consumed by the core driver when selecting clocks, handling common IRQs, identifying hardware, and managing shared supplies. The per-instance driver consumes the same definitions to program conversions, triggers, calibration, oversampling, channel preselection, DMA, and internal channels.

## Dependencies

The header depends on Linux bit helpers and I/O memory types. It intentionally avoids owning any platform logic, but both C files must include it to agree on register offsets and the layout of `struct stm32_adc_common`.

## Integration Points

`struct stm32_adc_common` is stored as parent driver data by the core driver and retrieved by child ADC instances. Register and bit definitions link the compatible-specific tables in both C files. The physical base field supports DMA source-address programming in the child driver.

## Risks

Incorrect offsets or masks here affect both core and child drivers across multiple SoC families. Some macros alias similar but not identical register layouts, such as H7 versus MP13 resolution and DMA fields, so variant tables must pair the right masks with the right compatible. Changes to `struct stm32_adc_common` require coordinated updates in both users.

## Test and Build Signals

Build signals come from compiling both STM32 ADC drivers for all supported compatibles. Runtime signals include correct child IRQ routing, DMA source addresses, trigger/oversampling/resolution programming, calibration register access, MP1/MP13 hardware identification, and shared common-lock behavior.
