# Research: sources/linux/drivers/iio/dac/stm32-dac-core.h

## Purpose
This header defines the shared register map constants and common data structure used by the STM32 DAC core and channel drivers. It is the local contract between `stm32-dac-core.c` and `stm32-dac.c`.

## Important APIs/Data Structures
Register offsets include `STM32_DAC_CR`, right-aligned 12-bit holding registers `STM32_DAC_DHR12R1` and `STM32_DAC_DHR12R2`, and output data registers `STM32_DAC_DOR1` and `STM32_DAC_DOR2`. Control bits include `STM32_DAC_CR_EN1`, `STM32_DAC_CR_EN2`, and H7-specific `STM32H7_DAC_CR_HFSEL`. `struct stm32_dac_common` stores a shared `regmap`, reference voltage in millivolts, and the high-frequency selection flag.

## Control Flow
The header has no executable control flow. Its definitions are consumed by the core driver when initializing shared resources and by the per-channel driver when enabling/disabling channels and reading/writing data registers.

## Dependencies
The only included dependency is `<linux/regmap.h>`, because `struct stm32_dac_common` contains a `struct regmap *`.

## Integration Points
The parent core driver fills `stm32_dac_common`. Child channel drivers obtain it from parent driver data and use the register constants to access shared hardware through regmap. The `hfsel` flag coordinates a timing delay in the child driver after enabling a channel.

## Risks
Any change to register offsets or bit definitions affects both parent and child drivers. The header intentionally exposes only shared state; adding per-channel state here would blur ownership. `vref_mv` is a cached millivolt value, so consumers should not assume it dynamically tracks regulator changes.

## Test/Build Signals
Build validation comes from both STM32 DAC source files including this header successfully. Functional signals are indirect: channel enable bits, DHR/DOR raw access, scale reporting from `vref_mv`, and H7 HFSEL handling all depend on these definitions.
