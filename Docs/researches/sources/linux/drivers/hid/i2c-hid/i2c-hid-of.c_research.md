# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-of.c

## Purpose
This file is the generic Open Firmware / device-property HID-over-I2C wrapper. It reads descriptor address, optional reset delays, supplies, reset GPIO, and touchscreen inversion properties, then delegates protocol handling to the shared I2C HID core.

## Important APIs/Data Structures
- `struct i2c_hid_of` stores `i2chid_ops`, the I2C client, optional reset GPIO, two supplies (`vdd`, `vddl`), and post-power/post-reset delays.
- `i2c_hid_of_power_up()` enables supplies, waits, deasserts reset, and waits again.
- `i2c_hid_of_power_down()` asserts reset and disables supplies.
- `i2c_hid_of_probe()` reads properties and calls `i2c_hid_core_probe()`.
- The driver matches OF compatible `hid-over-i2c` and I2C IDs `hid` / `hid-over-i2c`.

## Control Flow
Probe allocates wrapper state, assigns power callbacks, reads required `hid-descr-addr` and validates it fits in 16 bits, consumes optional `post-power-on-delay-ms` and internal `post-reset-deassert-delay-ms`, gets optional reset GPIO asserted, acquires `vdd` and `vddl`, maps touchscreen inversion booleans to HID quirks, and invokes the common core.

Power-up enables both regulators in bulk, waits any post-power delay, deasserts reset, then waits the post-reset delay. Power-down asserts reset first and disables both supplies in bulk.

## Dependencies
- Linux device properties, OF, GPIO consumer, regulator bulk API, I2C, HID, PM, and module APIs.
- `i2c-hid.h` for the common core contract.
- Device properties `hid-descr-addr`, `post-power-on-delay-ms`, `post-reset-deassert-delay-ms`, `touchscreen-inverted-x`, and `touchscreen-inverted-y`.

## Integration Points
- Generic DT/firmware-described devices bind here when no more specific wrapper is needed.
- `i2c_hid_core_probe()` receives the parsed descriptor address and initial inversion quirks.
- Core PM/remove/shutdown callbacks are reused directly.
- The wrapper power callbacks define the platform electrical state around core reset and HID transactions.

## Risks
- `post-reset-deassert-delay-ms` is documented as a kernel-internal property, so adding it to DT without bindings would create ABI problems.
- A missing or out-of-range `hid-descr-addr` prevents probing.
- Bulk regulators assume the hardware has exactly the generic `vdd` and `vddl` supply names.
- Inversion properties affect HID input interpretation globally for the device.

## Test/Build Signals
- Builds as the generic OF/I2C HID module with async probe preference.
- Probe logs identify missing descriptor address or bad 32-bit values.
- Successful operation is signaled by common core descriptor validation, IRQ registration, and HID device registration.
