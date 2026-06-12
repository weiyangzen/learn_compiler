# Research: sources/linux/include/linux/iio/timer/stm32-lptim-trigger.h

## Purpose
Defines the public trigger names for STM32 low-power timer IIO triggers.

## Important APIs/Data Structures
String macros identify LPTIM trigger outputs such as LPTIM1, LPTIM2, and LPTIM3 output compare trigger names.

Representative macros/constants: `_STM32_LPTIM_TRIGGER_H_`, `LPTIM1_OUT`, `LPTIM2_OUT`, `LPTIM3_OUT`, `LPTIM4_OUT`, `LPTIM5_OUT`, `LPTIM1_CH1`, `LPTIM1_CH2`, `LPTIM2_CH1`, `LPTIM2_CH2`, `LPTIM3_CH1`, `LPTIM4_CH1`.
Representative prototypes/inlines: `bool is_stm32_lptim_trigger(struct iio_trigger *trig);`; `pr_warn_once("stm32 lptim_trigger not linked in\n");`.

## Control Flow
Drivers and firmware bindings use these stable names to match IIO trigger providers and consumers.

## Dependencies
- Direct includes: `linux/iio/iio.h`, `linux/iio/trigger.h`.
- Configuration gates observed: `CONFIG_IIO_STM32_LPTIMER_TRIGGER`.

## Integration Points
Complements STM32 timer-trigger support and IIO trigger lookup by name.

## Risks
The header is name-only, so correctness depends on exact string matching with provider registration and device-tree or consumer references.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
