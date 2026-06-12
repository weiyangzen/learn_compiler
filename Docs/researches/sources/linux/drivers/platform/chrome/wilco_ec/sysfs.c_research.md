# Research: sources/linux/drivers/platform/chrome/wilco_ec/sysfs.c

## Purpose
This file creates sysfs attributes for Wilco EC information and simple EC-controlled settings. It exposes firmware identity strings, USB charging behavior, and a write-only boot-on-AC setting.

## Important APIs/Data Structures
The sysfs group contains `boot_on_ac`, `build_date`, `build_revision`, `model_number`, `usb_charge`, and `version`. Packed request/response structures model legacy EC commands for CMOS auto-on, USB charge, and EC info queries.

## Control Flow
`wilco_ec_add_sysfs` creates the attribute group on the Wilco platform device; `wilco_ec_remove_sysfs` removes it. `boot_on_ac_store` parses a boolean-like `0` or `1`, builds command `0x7C` subcommand `0x03`, and sends a no-response legacy mailbox command. EC information show methods call `get_info`, which sends command `0x38` with an info operation and prints the returned fixed-width string. `usb_charge_show` sends command `0x39` with GET and prints the response value; `usb_charge_store` validates `0` or `1` and sends SET.

## Dependencies
The file depends on the Wilco EC mailbox API, sysfs helpers, packed command structures, and the core driver setting the platform device drvdata to `struct wilco_ec_device`.

## Integration Points
The core Wilco driver invokes the add/remove helpers during probe/remove. Userspace accesses attributes under the Wilco EC platform device, documented by the file comment as `/sys/bus/platform/devices/GOOG000C:00/`.

## Risks
Information strings may not be null-terminated, so `sysfs_emit` uses a fixed precision. `boot_on_ac_store` does not inspect a response because the message has no response buffer. USB charge response status is checked, but the returned value is not range-validated before printing. All attributes rely on legacy mailbox command semantics.

## Test/Build Signals
Build with `CONFIG_WILCO_EC`. Test sysfs group creation/removal, valid and invalid boolean writes, EC info string display without null termination, USB charge get/set success and EC status failure, and mailbox error propagation for each attribute.
