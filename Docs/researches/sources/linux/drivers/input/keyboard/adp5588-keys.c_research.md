# Research: sources/linux/drivers/input/keyboard/adp5588-keys.c

## Purpose
This file implements an I2C keypad and GPIO-expander driver for ADP5588/ADP5587 devices. It can run as a matrix keypad, a GPIO-only expander, and optionally a GPIO interrupt controller for unused pins.

## Important APIs and Data Structures
- Register and bit macros define device configuration, event FIFO, GPIO banks, interrupts, debounce, pulls, and key event format.
- `struct adp5588_kpad` stores the I2C client, input device, IRQ timing workaround state, matrix dimensions, unlock keys, GPIO-only flag, keycodes, GPIO mapping, `gpio_chip`, lock, and cached GPIO registers.
- `adp5588_fw_parse()` parses matrix properties, keymap, autorepeat, optional `adi,unlock-keys`, or detects GPIO-only mode.
- `adp5588_report_events()` reads key event registers, dispatching keypad events to input or GPI events to nested GPIO IRQs.
- GPIO helpers implement direction, value, pull configuration, IRQ masking/unmasking, and GPIO chip registration.
- `adp5588_setup()` programs keypad selection, unlock keys, clears event FIFO/status, and enables keypad interrupts.

## Control Flow
Probe checks SMBus byte-data support, allocates state and input, parses firmware, enables the `vcc` regulator, optionally toggles reset GPIO, reads device revision, applies a delayed-readout workaround for older revisions, sets input identity, registers the input device, configures keypad hardware, exports unused pins as GPIOs, and requests a threaded IRQ if available. The hard IRQ timestamps the interrupt and wakes the thread. The threaded IRQ waits if the revision workaround is active, reads interrupt status, drains key events, reports input or nested GPIO IRQs, synchronizes input, and clears status. Remove disables the configuration register.

## Dependencies
The driver depends on I2C/SMBus, input matrix keymap helpers, gpiolib and gpiolib irqchip helpers, IRQ core, regulators, optional reset GPIO, firmware properties, pinconf constants, and PM sleep helpers. Kconfig selects `GPIOLIB`, `GPIOLIB_IRQCHIP`, and `INPUT_MATRIXKMAP`.

## Integration Points
It registers I2C IDs `adp5588-keys` and `adp5587-keys`, plus OF compatibles `adi,adp5588` and `adi,adp5587`. Firmware supplies matrix dimensions/keymap, optional `adi,unlock-keys`, optional reset GPIO, optional `interrupt-controller`, and regulator. Unused keypad/GPI pins are exported through a dynamic `gpio_chip`; GPI events can become nested IRQs.

## Risks
This driver combines input, GPIO, and IRQ-controller behavior, so changes can regress non-keypad use cases. The old-silicon delayed-readout path stores delay in jiffies but compares through ktime-derived microsecond sleeps, so timing changes need care. GPIO pull disable update uses cached state and must preserve unrelated bits. Event FIFO overflow is only logged. Unlock-key validation intentionally rejects GPI unlock keys despite datasheet possibilities.

## Test and Build Signals
Build requires `CONFIG_KEYBOARD_ADP5588`, I2C, gpiolib, irqchip support, and matrix keymap helpers. Runtime validation should cover keypad mode, GPIO-only mode, GPIO get/set/direction, GPIO IRQ edge handling, old-revision delay, reset/regulator paths, unlock keys, FIFO overflow logging, suspend/resume IRQ disable/enable, and OF/I2C ID matching.
