# Research: sources/linux/drivers/input/misc/ariel-pwrbutton.c

## Purpose
This file implements the Dell Wyse 3020 "Ariel" embedded-controller power-button input driver. It uses a simple SPI transaction to read EC keyboard data after an interrupt and reports `KEY_POWER` presses/releases.

## Important APIs and Data Structures
`struct ec_input_response` is the packed five-byte SPI response with a header and up to three data bytes. Header helper macros extract the message counter, size, and type.

`struct ariel_pwrbutton` stores the SPI device, input device, and last seen message counter. Important functions are `ec_input_read()`, `ec_input_interrupt()`, and `ariel_pwrbutton_probe()`.

## Control Flow
Probe requires an SPI IRQ, allocates private state and an input device, registers `KEY_POWER`, performs an initial EC read to seed the message counter, and requests a threaded IRQ.

The IRQ handler reads a response using the fixed request `{ 0x00, 0x5a, 0xa5, 0x00, 0x00 }`. It ignores duplicate counters and non-keyboard message types, then maps scan code `0x74` to power press and `0xf4` to power release.

## Dependencies
The driver depends on Linux SPI, threaded IRQs, input core, OF matching, and SPI device ID matching. It is matched by `dell,wyse-ariel-ec-input` or `wyse-ariel-ec-input`.

## Integration Points
The platform firmware/device tree must describe the EC SPI function and IRQ. Userspace sees a generic input device named `Power Button` with `KEY_POWER`.

## Risks
Only two scan codes are understood; other EC keyboard data is ignored with debug output. Duplicate-counter filtering assumes the two-bit counter changes for every new payload. The driver treats read failures as handled IRQs, so persistent SPI failures appear as log errors rather than probe-time removal.

## Test and Build Signals
Build requires SPI and input support. Runtime tests should verify initial EC read during probe, threaded IRQ invocation, correct press/release reporting for `0x74` and `0xf4`, duplicate message suppression, and successful matching through OF or SPI ID tables.
