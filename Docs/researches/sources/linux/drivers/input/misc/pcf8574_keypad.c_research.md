# Research: sources/linux/drivers/input/misc/pcf8574_keypad.c

## Purpose
This file implements a keypad input driver for a 16-button matrix connected through a PCF8574 I2C I/O expander. It scans rows/columns by writing masks to the expander and reports key transitions on IRQ.

## Important APIs/Data Structures
`pcf8574_kp_btncode[]` maps scan positions to Linux key codes. `struct kp_data` stores the mutable keymap, input device, I2C client, name/phys strings, and last scanned state. `read_state()` writes row/column masks, reads expander state, derives x/y indexes, and returns a 1-based key position or an out-of-range no-key state.

## Control Flow
`pcf8574_kp_probe()` verifies the expander accepts an initial write, allocates private/input objects manually, installs keymap metadata and EV_KEY capabilities, initializes name and phys, records initial state, requests a low-triggered threaded IRQ, registers input, and stores client data. `pcf8574_kp_irq_handler()` scans the next state; when it differs from `laststate`, it reports either a press for the new in-range state or a release for the previous state, syncs input, and updates `laststate`.

Suspend disables the IRQ and resume enables it. Remove frees the IRQ, unregisters input, and frees private memory.

## Dependencies
The driver depends on I2C SMBus byte operations, threaded IRQs, the input core, workqueue header inclusion, and PM sleep helpers. It registers as I2C driver `pcf8574_keypad`.

## Integration Points
The board must provide an I2C client with an IRQ line. User space receives a BUS_I2C input device named `pcf8574_keypad` with a 17-entry keymap where index 0 is reserved.

## Risks
The scan algorithm appears designed for one key at a time; multiple simultaneous key presses can collapse into ambiguous x/y values. I2C read/write errors in `read_state()` are not propagated. The keymap initialization checks `lp->btncode[i] <= KEY_MAX` before assigning from the constant table, so the condition is based on zero-initialized storage rather than the constant keycode.

## Test/Build Signals
Build hooks are `MODULE_DEVICE_TABLE(i2c, pcf8574_kp_id)` and `module_i2c_driver(pcf8574_kp_driver)`. Testing should cover all 16 keys, no-key release, IRQ low trigger, I2C read/write failures, suspend/resume IRQ masking, custom keymap operations, and remove cleanup.
