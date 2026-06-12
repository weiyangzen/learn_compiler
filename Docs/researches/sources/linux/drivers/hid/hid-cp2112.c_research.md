# Research: sources/linux/drivers/hid/hid-cp2112.c

## Purpose
This driver binds the Silicon Labs CP2112 USB HID-to-SMBus bridge and exposes the chip as a Linux I2C/SMBus adapter plus an eight-line GPIO controller with polled GPIO interrupt support. It also exposes programmable USB identity, power, release, and string fields through sysfs attributes backed by CP2112 HID feature reports.

## Important APIs/Data Structures
- `struct cp2112_device` is the central per-device state. It owns the `i2c_adapter`, `hid_device`, wait queue, raw read buffers, transfer status, GPIO chip, shared HID report buffer, mutex, delayed GPIO poll work, IRQ mask, and previous GPIO state.
- Packed report structures such as `cp2112_smbus_config_report`, `cp2112_usb_config_report`, `cp2112_read_req_report`, `cp2112_write_read_req_report`, `cp2112_write_req_report`, `cp2112_force_read_report`, `cp2112_xfer_status_report`, and `cp2112_string_report` encode CP2112 raw HID feature/output report layouts.
- `cp2112_hid_get()` and `cp2112_hid_output()` wrap `hid_hw_raw_request()` and `hid_hw_output_report()` with temporary DMA-safe buffers.
- `smbus_algorithm` connects `cp2112_i2c_xfer()`, `cp2112_xfer()`, and `cp2112_functionality()` into the I2C core.
- GPIO operations are implemented through `cp2112_gpio_direction_input()`, `cp2112_gpio_direction_output()`, `cp2112_gpio_get()`, and `cp2112_gpio_set()`.
- `cp2112_gpio_irqchip` supplies a nested, polled IRQ chip layered over the GPIO chip.
- `CP2112_CONFIG_ATTR` and `CP2112_PSTR_ATTR` generate sysfs show/store handlers for OTP-like USB configuration and UTF-16 string reports.

## Control Flow
`cp2112_probe()` allocates state, parses and starts HID with hidraw only, opens the HID device, powers it fully, reads version and SMBus configuration, forces `retry_time` to one, registers an I2C adapter, registers the GPIO chip with an IRQ domain, creates the sysfs attribute group, adjusts sysfs modes according to the lock byte, and then returns the device to normal power. Failure paths unwind HID, I2C, GPIO, power, and sysfs setup in reverse order.

For SMBus or I2C transfers, `cp2112_xfer()` and `cp2112_i2c_xfer()` build an output report for the requested transaction, power the device to `PM_HINT_FULLON`, submit the report, poll transfer status with `cp2112_xfer_status()`, cancel on repeated busy timeout, and optionally drain read data with `cp2112_read()`. `cp2112_raw_event()` receives asynchronous transfer-status and read-response reports, updates `xfer_status` or `read_data`, flips atomics, and wakes the wait queue used by the synchronous transfer path.

GPIO direction and value operations serialize on `dev->lock`, fetch or update CP2112 GPIO feature reports, and preserve the configured `gpio_push_pull` bitmask. GPIO IRQ startup enables periodic delayed work; the poll callback reads all GPIO lines, compares against `gpio_prev_state`, checks each mapped IRQ trigger type, and dispatches `handle_nested_irq()` for matching level or edge conditions. Removal tears down sysfs, I2C, poll work, GPIO, and HID.

## Dependencies
- Linux HID core for parsing, raw requests, report output, hidraw exposure, power hints, driver data, and raw-event callbacks.
- Linux I2C core for `struct i2c_adapter`, SMBus transfer callbacks, adapter registration, and functionality flags.
- Linux GPIO and IRQ core for `gpio_chip`, `gpio_irq_chip`, nested IRQ handling, IRQ masking, and delayed polling.
- Sysfs, USB descriptor constants, NLS UTF-8/UTF-16 conversion helpers, workqueues, atomics, wait queues, mutexes, endian helpers, and `hid-ids.h` CP2112 IDs.

## Integration Points
- Registers as HID driver `cp2112` for `USB_VENDOR_ID_CYGNAL` / `USB_DEVICE_ID_CYGNAL_CP2112`.
- Presents an I2C adapter named from the hidraw minor and classed as `I2C_CLASS_HWMON`.
- Presents a dynamic-base GPIO controller named `cp2112_gpio` with eight sleepable GPIOs and optional nested IRQs.
- Provides sysfs attributes on the HID device for `vendor_id`, `product_id`, `max_power`, `power_mode`, `release_version`, `manufacturer`, `product`, and `serial`.
- Relies on HID raw reports rather than standard HID input mapping; `hid_hw_start()` uses `HID_CONNECT_HIDRAW`.

## Risks
- The SMBus/I2C path depends on asynchronous raw events arriving within `RESPONSE_TIMEOUT`; missing reports produce timeout errors and can leave hardware state uncertain.
- Only one status or read request is expected in flight. Concurrent access from I2C clients is effectively serialized by the I2C core, but future call paths must preserve that assumption.
- Multi-message I2C is narrowly supported: rev 1 hardware has no repeated start, and only a write followed by read to the same address is accepted on newer hardware.
- GPIO IRQs are polling-based, so latency, missed very short pulses, and workqueue scheduling delays are inherent.
- Sysfs chmod state is advisory and intentionally racy; CP2112 lock bytes enforce the real programming restrictions.
- String conversion uses report-sized buffers with CP2112-specific length fields; malformed firmware responses can only be contained by the explicit length checks.

## Test/Build Signals
- Build coverage requires HID, HIDRAW, I2C, GPIO, IRQ, workqueue, sysfs, USB, and NLS APIs to compile together.
- Probe-time logs for version, adapter registration, GPIO registration, sysfs creation, and power-management errors are primary bring-up signals.
- Functional smoke tests should cover I2C read/write, SMBus byte/word/block operations, GPIO input/output configuration, GPIO value reads/writes, sysfs show/store paths, and hot-unplug during GPIO polling or I2C waits.
- `i2cdetect` or simple I2C client transactions can validate adapter exposure; GPIO userspace tools can validate line operations; hidraw/debug logs can validate CP2112 report exchange.
