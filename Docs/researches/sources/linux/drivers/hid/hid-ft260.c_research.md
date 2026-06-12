# Research: sources/linux/drivers/hid/hid-ft260.c

## Purpose
`hid-ft260.c` implements a HID transport driver for the FTDI FT260 USB HID-to-I2C bridge. It exposes the I2C side as a Linux `i2c_adapter`, translates I2C and SMBus operations into FT260 HID feature/output reports, receives I2C read data through HID input reports, and publishes sysfs controls for chip status, I2C/UART mode, clocking, and I2C reset.

## Important APIs/data structures
The central state is `struct ft260_device`, which owns the `i2c_adapter`, `hid_device`, read completion, transaction mutex, output buffer, wakeup timing, active read buffer/index/length, and cached bus clock. The file defines packed HID report layouts for chip/system/I2C status, system clock/mode/reset/speed commands, I2C write/read requests, and I2C input responses. `ft260_hid_feature_report_get()`, `ft260_hid_feature_report_set()`, and `ft260_hid_output_report()` wrap `hid_hw_raw_request()` and `hid_hw_output_report()`. `ft260_i2c_algo` binds `master_xfer`, `smbus_xfer`, and `functionality`, while `ft260_attr_group` binds the sysfs attributes.

## Control flow
Probe requires USB HID, allocates `ft260_device`, parses and starts/opens HID, reads the chip-version feature report, verifies that the current USB interface exposes the I2C function, initializes the I2C adapter, probes/reset-checks bus status, registers the adapter, then creates sysfs attributes. Normal I2C transfers enter `ft260_i2c_xfer()`, take `dev->lock`, force HID full-power mode, and dispatch either single read/write or a combined write-then-read path. Writes split into at most 60-byte data reports and poll `FT260_I2C_STATUS`; reads issue read-request reports, arm `dev->read_buf`, wait for `ft260_raw_event()` to complete the transfer, then poll status. SMBus operations map supported SMBus sizes onto the same write/read helpers. Removal unregisters sysfs and the I2C adapter and closes/stops HID.

## Dependencies
The file depends on the HID core, hidraw-style raw requests, USB interface inspection, the I2C core, completions, mutexes, jiffies/timers, and the local `hid-ids.h` FTDI IDs. It also relies on the FT260 report protocol constants encoded in the file.

## Integration points
The HID driver is registered through `module_hid_driver(ft260_driver)` with an ID table for `USB_VENDOR_ID_FUTURE_TECHNOLOGY` and `USB_DEVICE_ID_FT260`. It integrates upward as an I2C bus via `i2c_add_adapter()`, so other kernel I2C client drivers can bind to devices behind the bridge. HID input reports are consumed in `.raw_event`; sysfs attributes attach to `hdev->dev.kobj`; power management hints are issued through `hid_hw_power()`.

## Risks
Read completion depends on correct sequencing between `ft260_i2c_read()` and `.raw_event`; unexpected reports or length mismatches are rejected but can fail transfers. The combined write/read helper supports only first messages up to two bytes, matching `ft260_i2c_quirks`; callers outside that pattern get `-EOPNOTSUPP`. Status polling and the 5-second wakeup workaround are timing-sensitive. Sysfs stores trust numeric input ranges only through type conversion, leaving semantic validity to the device. Error paths usually reset I2C, which can disrupt other clients on the adapter.

## Test/build signals
Build coverage requires `CONFIG_HID_FT260` or equivalent HID driver selection plus I2C support. Runtime signals include probe logs for chip code and USB HID version, `i2c_add_adapter()` success, sysfs group creation, and successful `i2cdetect`/client transfers through the created adapter. Useful fault tests include short/oversized input reports, busy/status-error responses, transfer timeout, unsupported combined message lengths, and sysfs clock/mode writes.
