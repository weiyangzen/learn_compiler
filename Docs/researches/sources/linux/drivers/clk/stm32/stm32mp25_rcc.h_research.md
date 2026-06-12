# Research: sources/linux/drivers/clk/stm32/stm32mp25_rcc.h

## Purpose
This header defines the STM32MP25 RCC register layout. It serves as a hardware contract for code that configures secure and privileged access, resource ownership, clock routing, prescalers, fine dividers, calibration blocks, and PLL4-PLL8 control on STM32MP25 systems.

## Important APIs/data structures
The file exports only preprocessor symbols:
- Security and privilege banks: `RCC_SECCFGR0..3`, `RCC_PRIVCFGR0..3`, `RCC_RCFGLOCKR0..3`.
- Per-resource ownership and semaphore registers beginning at `RCC_R0CIDCFGR`/`RCC_R0SEMCR` and continuing through a large numbered sequence.
- Divider and PLL control families: `RCC_PREDIV*CFGR`, `RCC_FINDIV*CFGR`, `RCC_FCALC*`, `RCC_PLL4CFGR*` to `RCC_PLL8CFGR*`.
- Version/identity registers at the end of the map.

## Control flow
No executable logic exists in the header. In practice, control flow lives in callers that use these offsets to traverse the RCC block: configure access policy, set divider chains, program PLLs, check calibration status, and expose clocks or resets to the rest of the SoC.

## Dependencies
This file is nearly pure macro data. It has no includes and therefore relies on consumers for any supporting bitfield helpers or typed MMIO accessors.

## Integration points
The file integrates with STM32 clock and reset drivers that need a stable symbolic register map. The repeated divider register families imply usage by generic loops or tables in the consumer, while the `CIDCFGR`/`SEMCR` series ties RCC programming into broader security/resource-isolation infrastructure.

## Risks
The large repetitive address space is the main maintenance risk. Reviewers can easily miss a skipped offset or duplicated entry. Because the file contains offsets only, correctness also depends on external knowledge of field encoding; if that drifts, the wrong register can be programmed with apparently valid code.

## Test/build signals
There are no tests or build targets in this header. Practical validation depends on downstream code compiling and on runtime clock/reset initialization against STM32MP25 silicon or platform emulation.
