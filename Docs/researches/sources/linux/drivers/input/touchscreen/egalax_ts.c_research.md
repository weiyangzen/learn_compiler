# Research: sources/linux/drivers/input/touchscreen/egalax_ts.c

## Purpose

This file implements an I2C multitouch driver for EETI eGalax controllers. It wakes the controller, requests a firmware-version response, decodes 10-byte multitouch packets on interrupt, and reports up to five MT slots.

## Important APIs/Data Structures

- `struct egalax_ts` stores the I2C client and input device.
- `egalax_ts_interrupt()` reads a packet, validates report mode and contact state, and reports one contact slot per interrupt.
- `egalax_wake_up_device()` toggles a `wakeup` GPIO from output high to low/input to wake the controller.
- `egalax_firmware_version()` sends a vendor command requesting firmware version data.
- PM helpers send a suspend command or wake the controller depending on wakeup capability.

## Control Flow

Probe allocates state/input, wakes the controller through GPIO, sends the firmware-version command, configures single-touch and multitouch ABS ranges, initializes five MT slots, requests the IRQ, and registers input. On interrupt, the driver retries reads on `-EAGAIN` up to 100 times, ignores non-multitouch report modes, parses valid/id/down bits plus X/Y/Z, rejects invalid or out-of-range IDs, reports the slot state, emits position/pressure only for down events, updates pointer emulation, and syncs. Suspend either enables IRQ wake or sends a fixed suspend command; resume disables IRQ wake or wakes the device through GPIO.

## Dependencies

- I2C master send/recv.
- GPIO descriptor named `wakeup`.
- Linux input MT helpers.
- OF compatible `eeti,egalax_ts` and I2C ID `egalax_ts`.

## Integration Points

- Board wiring must allow the interrupt GPIO to be temporarily driven as wakeup GPIO.
- Input consumers get both legacy ABS_X/Y and multitouch ABS_MT_POSITION_X/Y ranges.
- Firmware-version command is used as a probe sanity check even though the response is not parsed here.

## Risks

- `id > MAX_SUPPORT_POINTS` allows ID equal to five while slots were initialized for five slots indexed 0-4.
- The driver handles one contact packet per interrupt rather than a whole frame of all contacts.
- Non-MT report modes are silently ignored.
- Wakeup GPIO acquisition is mandatory for probe in this implementation.

## Test/Build Signals

- Build signal: `module_i2c_driver(egalax_ts_driver)` registers the driver.
- Probe signal: wakeup GPIO toggling, firmware command send, IRQ request, and input registration must succeed.
- Runtime signal: MT report packets should emit slot state, ABS_MT_POSITION_X/Y, ABS_MT_PRESSURE, pointer emulation, and sync.
- PM signal: non-wakeup suspend should successfully send the 10-byte suspend command.
