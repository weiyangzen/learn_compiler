# Research: sources/linux/drivers/iio/trigger/stm32-timer-trigger.c

## Purpose
This driver exposes STM32 general-purpose timer outputs as IIO triggers and, for timer instances with valid trigger inputs, as an IIO counter-like hardware-triggered device.

## Important APIs/Data Structures
- `triggers_table[][]` lists triggers produced by each timer index.
- `valids_table[][]` and `stm32h7_valids_table[][]` list accepted input triggers for counter validation.
- `struct stm32_timer_trigger` stores regmap, clock, max auto-reload, trigger tables, TRGO2 support, lock, registered trigger list, and PM register backup.
- Sysfs attributes expose sampling frequency and master mode for TRGO/TRGO2 triggers.
- IIO count channel exposes raw count, enable, scale, preset, enable mode, and trigger mode.

## Control Flow
Probe reads the timer `reg` index, selects SoC config, optionally creates an IIO count device when valid input triggers exist, initializes regmap/clock state from the parent MFD, detects TRGO2 support by write/readback, and registers all output triggers. Frequency writes compute prescaler and ARR from the parent clock, configure master mode, force update, and enable the timer. Frequency zero stops the timer. Counter writes control count and enable state. PM suspend backs up timer registers and disables the clock; resume restores registers and re-enables the timer if it was active.

## Dependencies
The file depends on STM32 timer MFD definitions, regmap, clocks, platform-device APIs, IIO core/sysfs/trigger APIs, mutex guard helpers, and OF matching. It is selected by `CONFIG_IIO_STM32_TIMER_TRIGGER`.

## Integration Points
The driver is a child of STM32 timer MFD devices and supplies named triggers to ADC/DAC or other IIO consumers. It exports `is_stm32_timer_trigger()` for validation by related drivers. The deprecated IIO count path still integrates trigger validation through `validate_trigger`.

## Risks
Prescaler/period calculation must avoid exceeding hardware limits; invalid or very low frequencies can fail. The driver avoids touching timers with active capture/compare channels, but shared use with other MFD children remains sensitive. Trigger tables must match SoC timer numbering. The source contains duplicated lines in the shown code around frequency read and trigger-mode function declaration, which should be watched in builds.

## Test/Build Signals
Build under STM32 timer MFD configurations and `COMPILE_TEST`. Runtime tests should register expected trigger names per timer, set/read sampling frequency, switch master modes, validate accepted/rejected input triggers, exercise counter enable/preset, and suspend/resume with an active timer.
