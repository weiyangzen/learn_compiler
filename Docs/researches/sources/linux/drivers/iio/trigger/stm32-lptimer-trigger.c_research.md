# Research: sources/linux/drivers/iio/trigger/stm32-lptimer-trigger.c

## Purpose
This platform driver registers STM32 low-power timer output channels as IIO hardware triggers for ADC/DAC-style hardware-triggered devices.

## Important APIs/Data Structures
- `struct stm32_lptim_cfg` selects the trigger-name table and number of timer instances for a SoC family.
- `stm32_lptim_triggers[][]` and `stm32mp25_lptim_triggers[][]` list trigger names per LPTIM index.
- `struct stm32_lptim_trigger` stores the device and selected trigger-name array.
- `stm32_lptim_trigger_ops.validate_device` accepts only IIO devices with `INDIO_HARDWARE_TRIGGERED`.
- `is_stm32_lptim_trigger()` exports trigger-type detection.

## Control Flow
Probe allocates private state, reads the `reg` property as the LPTIM index, retrieves match data, validates the index, selects trigger names, and registers each listed trigger with devm allocation. The validate callback rejects non-hardware-triggered consumers. Trigger type checking is exported for other STM32 drivers.

## Dependencies
The file depends on platform-device and device-property APIs, IIO trigger core, STM32 LPTIM trigger name definitions, STM32 low-power timer MFD headers, and OF matching. It is built by `CONFIG_IIO_STM32_LPTIMER_TRIGGER`.

## Integration Points
The driver is an MFD child of STM32 LPTIM hardware and exposes named triggers consumed by STM32 ADC/DAC IIO devices. Compatible strings select MP15/H7/MP13-style or MP25-style trigger tables.

## Risks
Incorrect `reg` values reject probe or expose the wrong trigger names. The trigger validation is broad and checks only hardware-triggered mode, so finer hardware compatibility must be enforced elsewhere. Trigger-name tables must stay aligned with SoC bindings and MFD index numbering.

## Test/Build Signals
Build under STM32 MFD configurations and `COMPILE_TEST`. Runtime tests should probe each supported compatible, verify trigger names for every valid `reg` index, reject out-of-range indices, and validate consumer binding from STM32 ADC/DAC devices.
