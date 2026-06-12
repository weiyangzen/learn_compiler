# Research: sources/linux/drivers/hid/hid-goodix-spi.c

## Purpose
`hid-goodix-spi.c` is a SPI transport driver that creates a HID device for Goodix GT7986U touchscreen firmware. It implements SPI register reads/writes, fetches the HID descriptor and report descriptor from device memory, bridges HID raw GET/SET_REPORT commands to Goodix command registers, handles interrupt-delivered input packages, and manages suspend/resume power commands.

## Important APIs/data structures
`struct goodix_ts_data` stores device, SPI, created HID device, HID descriptor, optional reset GPIO, report address, state flags, raw-request mutex, event buffer sizing, and a cacheline-aligned SPI transfer buffer. Packed protocol structures include `goodix_hid_report_header`, `goodix_hid_report_package`, `goodix_hid_report_event`, and `goodix_hid_desc`. `goodix_hid_ll_driver` supplies HID low-level callbacks: parse, start, stop, open, close, and raw_request.

## Control flow
SPI probe configures SPI mode/word size, allocates state and event buffer, obtains the optional reset GPIO, confirms the device by writing and reading the `0xAA` pattern, waits for firmware boot, initializes the HID child, then requests a threaded IRQ. HID initialization reads the Goodix HID descriptor, allocates a `hid_device`, fills bus/vendor/product/version/name, attaches the low-level driver, and calls `hid_add_device()`. HID parse reads the report descriptor over SPI and calls `hid_parse_report()`. Start computes the largest report size and grows the event buffer. Open/close set or clear `GOODIX_HID_STARTED`. IRQ handling reads the event header plus coordinate package, validates the ready flag and package length, sends input data to `hid_input_report()`, and optionally reads and emits an attached second package. Raw requests serialize on `hid_request_lock`, format i2c-hid-like command buffers, poll ACK readiness for GET_REPORT, and transfer report payloads through Goodix command/data registers.

## Dependencies
The driver depends on SPI core, HID low-level device APIs, GPIO descriptors, threaded IRQs, ACPI/OF/SPI ID matching, unaligned endian helpers, device-managed memory, and simple PM ops. It uses device-specific register addresses and constants declared in this file.

## Integration points
The outer driver registers as `goodix-spi-hid` with ACPI ID `GXTS7986`, OF compatible `goodix,gt7986u-spifw`, and SPI ID `gt7986u`. It exposes an inner HID device on `BUS_SPI`, allowing the standard HID/input stack to parse reports and create input devices. HID raw consumers use the low-level `.raw_request` path.

## Risks
The SPI protocol uses fixed memory addresses and buffer-size limits; descriptor or report sizes beyond `SZ_2K`-derived transfer limits fail. `goodix_hid_get_raw_report()` special-cases report number 3 for the Windows 8 signature and validates that returned report ID matches, which can reject devices with different conventions. IRQ handling assumes at most a coordinate package plus one attachment package. Suspend disables IRQ before sending sleep; resume enables IRQ before power-on, which relies on device/IRQ ordering being acceptable.

## Test/build signals
Build requires SPI, HID, optional ACPI/OF, GPIO, and PM support. Runtime signals include successful device confirm, HID descriptor/report parsing, `hid_add_device()` success, IRQ registration, and input reports flowing after HID open. Fault tests should cover failed confirm, oversized report descriptors, raw GET_REPORT ACK timeout, mismatched report IDs, event package size underflow/overflow, suspend/resume power commands, and HID destroy on probe failure.
