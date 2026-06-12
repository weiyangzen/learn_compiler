# Research: sources/linux/drivers/iio/adc/stm32-dfsdm.h

## Purpose
This header is the shared register and data-contract surface for the STM32 DFSDM core and ADC/audio drivers. It defines channel/filter register offsets, bit masks and field helpers, hardware identification registers, common filter/channel/core structures, SPI clock source enum values, and the exported core start/stop prototypes.

## Important APIs/Data Structures
- Register macros cover per-channel registers (`DFSDM_CHCFGR1`, `DFSDM_CHCFGR2`, `DFSDM_AWSCDR`, data input/watchdog registers), per-filter registers (`DFSDM_CR1`, `DFSDM_CR2`, `DFSDM_ISR`, `DFSDM_FCR`, data registers, watchdog threshold/status registers), and identification registers.
- Field helpers use `FIELD_PREP()` masks for channel serial interface, clock selection, channel enable, data mux/packing, filter enable, trigger selection, DMA/IRQ enables, oversampling, data extraction, and watchdog bits.
- `enum stm32_dfsdm_sinc_order` names FastSinc through Sinc5 filter orders.
- `struct stm32_dfsdm_filter_osr` stores computed oversampling ratios, shifts, resolution, bit count, and maximum sample value.
- `struct stm32_dfsdm_filter`, `struct stm32_dfsdm_channel`, and `struct stm32_dfsdm` are the common resource models shared across core and child drivers.

## Control Flow
This file has no executable control flow, but it constrains runtime behavior by defining how drivers compute register addresses and pack register fields. The core driver allocates `struct stm32_dfsdm` and resource arrays; the ADC driver fills channel/filter members, computes OSR fields, and writes register fields through the macros in this header.

## Dependencies
- Requires Linux bit operations and field-prep support through included kernel headers in users of this header.
- The public prototypes are implemented in `stm32-dfsdm-core.c` and called by `stm32-dfsdm-adc.c`.

## Integration Points
- The header is the ABI between the core DFSDM platform driver and child ADC/audio drivers inside this source subset.
- Register constants also define how DMA source addresses are derived for `DFSDM_RDATAR()` and `DFSDM_JDATAR()` in the ADC driver.
- `DFSDM_CHANNEL_SPI_CLOCK_*` values are parsed from firmware strings and written into channel configuration registers.

## Risks
- Register field mistakes propagate to multiple call sites; for example an incorrect mask or offset can silently corrupt hardware programming.
- `DFSDM_ISR_RCIP(v)` appears to use `DFSDM_ISR_RCIP` rather than the `_MASK` macro in the `FIELD_PREP()` argument, which is suspicious and should be checked by compilation and static analysis.
- Structures are shared by pointer between parent and child drivers; changes to member meaning or lifetime affect both files.

## Test/Build Signals
- Compile tests should exercise both core and ADC files because most macros are only validated when used.
- Static analysis should check `FIELD_PREP()` mask arguments and register-offset arithmetic.
- Runtime validation should read/write representative channel/filter fields on STM32H7 and STM32MP1-compatible register layouts.
