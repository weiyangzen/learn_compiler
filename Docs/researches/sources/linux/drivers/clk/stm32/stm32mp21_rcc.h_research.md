# Research: sources/linux/drivers/clk/stm32/stm32mp21_rcc.h

## Purpose
This header provides the STM32MP21 RCC register address map. Compared with STM32MP13, it is almost entirely a flat catalog of register offsets covering security/privilege configuration, resource ownership (`R*CIDCFGR`/`R*SEMCR`), reset and clock control, selector banks, divider banks, prescaler/fine-divider banks, frequency-calibration registers, and PLL4-PLL8 programming windows.

## Important APIs/data structures
There are no callable APIs. The exposed interface is the macro namespace:
- Global control and protection registers such as `RCC_SECCFGR0..3`, `RCC_PRIVCFGR0..3`, and `RCC_RCFGLOCKR0..3`.
- Resource assignment registers `RCC_R0CIDCFGR` through the long `RCC_R*` sequence.
- Clock topology registers such as `RCC_PREDIV*CFGR`, `RCC_FINDIV*CFGR`, `RCC_FCALC*`, and `RCC_PLL4CFGR*` through `RCC_PLL8CFGR*`.
- Identification registers `RCC_VERR`, `RCC_IDR`, and `RCC_SIDR`.

## Control flow
The file itself has no control flow. Consumer code will impose sequencing by selecting an RCC register group, programming dividers or PLL factors, and then coordinating resets, gates, or calibration using the offsets defined here.

## Dependencies
This file is self-contained and only depends on the preprocessor. Unlike `stm32mp13_rcc.h`, it does not encode bit masks locally, so most semantic dependencies live in the consuming driver or companion headers.

## Integration points
Its primary integration point is an STM32MP21 RCC driver that needs a canonical MMIO map. The long runs of `PREDIV` and `FINDIV` registers suggest integration with code that iterates over homogeneous divider banks instead of addressing each clock path manually.

## Risks
Because the file mostly exposes offsets without field definitions, consumers must know register layouts elsewhere. That split can reduce clutter here, but it also raises the risk of mismatching an offset from this file with bit definitions from another source. The dense sequential numbering also makes omissions or off-by-one errors hard to spot in review.

## Test/build signals
There are no direct tests, executable paths, or build hooks. Validation comes from successful compilation of the downstream RCC driver and from runtime probing that confirms the register map aligns with STM32MP21 hardware.
