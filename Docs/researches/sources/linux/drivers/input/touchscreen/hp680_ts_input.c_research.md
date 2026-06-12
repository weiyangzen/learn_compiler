# Research: sources/linux/drivers/input/touchscreen/hp680_ts_input.c

## Purpose
`hp680_ts_input.c` is a board-specific touchscreen driver for HP Jornada 680-class hardware. It samples resistive touchscreen coordinates through platform ADC channels after a pen-down interrupt.

## Important APIs/Data Structures
The file uses a global `struct input_dev *hp680_ts_dev` and one delayed work item. Core functions are `hp680_ts_interrupt()`, `do_softint()`, `hp680_ts_init()`, and `hp680_ts_exit()`.

## Control Flow
Initialization allocates an input device, sets ABS_X/ABS_Y ranges and `BTN_TOUCH`, requests `HP680_TS_IRQ`, and registers input. The IRQ disables itself and schedules delayed work. The work function checks the pen-down GPIO bit, enables scan circuitry, samples Y and X through `adc_single()`, disables scanning, rechecks pen state, reports coordinates and touch state if still down, syncs input, and reenables the IRQ. Exit frees IRQ, cancels work, and unregisters input.

## Dependencies
The driver depends on HP6xx machine headers, raw memory-mapped I/O, architecture ADC APIs, delayed work, interrupts, and input core.

## Integration Points
It is not a discoverable bus driver; it uses module init/exit and board constants such as `HP680_TS_IRQ`, `PHDR_TS_PEN_DOWN`, scan-control bits, and ADC channel IDs.

## Risks
The code is tightly bound to one platform’s registers and ADC API. IRQ data is `NULL`, and state is global, so it is single-device only. Coordinate scaling is raw ADC range based. Work re-enables IRQ at the end; failures in the middle would risk interrupt masking, though the current path has no error exits.

## Test/Build Signals
`module_init()`/`module_exit()` are the build/runtime registration signals. Runtime test signals are successful IRQ allocation and input registration; there are few diagnostics beyond IRQ allocation failure.
