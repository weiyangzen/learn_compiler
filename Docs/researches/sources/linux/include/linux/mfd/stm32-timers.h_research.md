# Research: sources/linux/include/linux/mfd/stm32-timers.h

## Purpose
This header defines STM32 general-purpose timer register fields, DMA/IRQ channel IDs, and the shared MFD timer container.

## Important APIs and Data Structures
The dominant symbol family is `TIM_CCER` across 186 lines. Representative macros/constants: `TIM_CR1`, `TIM_CR2`, `TIM_SMCR`, `TIM_DIER`, `TIM_SR`, `TIM_EGR`, `TIM_CCMR1`, `TIM_CCMR2`, `TIM_CCER`, `TIM_CNT`, `TIM_PSC`, `TIM_ARR`, `TIM_CCRx`, `TIM_CCR1`, `TIM_CCR2`, `TIM_CCR3`, and 89 more. Enums and enum-style groups: `stm32_timers_dmas`, `stm32_timers_irqs`. Representative enum values: `STM32_TIMERS_DMA_CH1`, `STM32_TIMERS_DMA_CH2`, `STM32_TIMERS_DMA_CH3`, `STM32_TIMERS_DMA_CH4`, `STM32_TIMERS_DMA_UP`, `STM32_TIMERS_DMA_TRIG`, `STM32_TIMERS_DMA_COM`, `STM32_TIMERS_MAX_DMAS`, `STM32_TIMERS_IRQ_GLOBAL_BRK`, `STM32_TIMERS_IRQ_UP`, `STM32_TIMERS_IRQ_TRG_COM`, `STM32_TIMERS_IRQ_CC`, and 1 more. Defined structs: `stm32_timers_dma`, `stm32_timers`. Callable interfaces or inline helpers: `stm32_timers_dma_burst_read`.

## Control Flow
The parent timer exposes a regmap, clock, optional DMA channels, and IRQ names to child drivers. Children program counter, prescaler, capture/compare, slave-mode, DMA burst, and status registers, using optional DMA burst reads when DMA support is reachable.

## Dependencies
Direct includes are `linux/clk.h`, `linux/dmaengine.h`, `linux/dma-mapping.h`, `linux/regmap.h`. It references kernel-facing types such as `completion`, `mutex`, `dma_chan`, `clk`, `regmap`, `device`.

## Integration Points
Integration points include clock providers, PWM/counter/timer child drivers, interrupt handlers, DMA setup where present, and regmap-backed register access shared by MFD cells.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Timer/ADC sequencers can race with IRQ, DMA, or child-driver ownership if enable bits and cached state are not updated atomically.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `stm32_timers_dma_burst_read`.
