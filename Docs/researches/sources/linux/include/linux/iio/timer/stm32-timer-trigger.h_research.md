# Research: sources/linux/include/linux/iio/timer/stm32-timer-trigger.h

## Purpose
Defines STM32 general-purpose/advanced timer IIO trigger names and a helper to identify STM32 timer triggers.

## Important APIs/Data Structures
Macros name TRGO, TRGO2, channel, and output-compare triggers for many STM32 timers. `is_stm32_timer_trigger()` is declared when STM32 timer trigger support is enabled and stubbed to false otherwise.

Representative macros/constants: `_STM32_TIMER_TRIGGER_H_`, `TIM1_TRGO`, `TIM1_TRGO2`, `TIM1_CH1`, `TIM1_CH2`, `TIM1_CH3`, `TIM1_CH4`, `TIM2_TRGO`, `TIM2_CH1`, `TIM2_CH2`, `TIM2_CH3`, `TIM2_CH4`, `TIM3_TRGO`, `TIM3_CH1`, `TIM3_CH2`, `TIM3_CH3`, `TIM3_CH4`, `TIM4_TRGO`.
Representative prototypes/inlines: `bool is_stm32_timer_trigger(struct iio_trigger *trig);`; `pr_warn_once("stm32-timer-trigger not linked in\n");`.

## Control Flow
Consumers compare or request a trigger by its macro name; enabled builds can validate whether an `iio_trigger` came from the STM32 timer provider.

## Dependencies
- Configuration gates observed: `CONFIG_IIO_STM32_TIMER_TRIGGER`.

## Integration Points
Used by STM32 ADC/DAC and IIO trigger plumbing that synchronizes sampling to hardware timers.

## Risks
The `CONFIG_IIO_STM32_TIMER_TRIGGER` stub changes behavior to always-false. Name mismatches or assuming every timer exposes every listed channel can break binding.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
