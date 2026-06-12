# Research: sources/linux/include/linux/mfd/stm32-lptimer.h

## Purpose
This header defines STM32 low-power timer register offsets, status/control bits, and the shared regmap/clock container used by child drivers.

## Important APIs and Data Structures
The dominant symbol family is `STM32_LPTIM` across 99 lines. Representative macros/constants: `STM32_LPTIM_ISR`, `STM32_LPTIM_ICR`, `STM32_LPTIM_IER`, `STM32_LPTIM_CFGR`, `STM32_LPTIM_CR`, `STM32_LPTIM_CMP`, `STM32_LPTIM_ARR`, `STM32_LPTIM_CNT`, `STM32_LPTIM_CCMR1`, `STM32_LPTIM_CCR2`, `STM32_LPTIM_HWCFGR2`, `STM32_LPTIM_HWCFGR1`, `STM32_LPTIM_VERR`, `STM32_LPTIM_DIEROK_ARROK`, `STM32_LPTIM_CMP2_ARROK`, `STM32_LPTIM_CMPOK_ARROK`, and 28 more. Enums and enum-style groups: none declared in this header. Defined structs: `stm32_lptimer`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/clk.h`, `linux/regmap.h`. It references kernel-facing types such as `clk`, `regmap`.

## Integration Points
Integration points include clock providers, PWM/counter/timer child drivers, interrupt handlers, DMA setup where present, and regmap-backed register access shared by MFD cells.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Timer/ADC sequencers can race with IRQ, DMA, or child-driver ownership if enable bits and cached state are not updated atomically.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
