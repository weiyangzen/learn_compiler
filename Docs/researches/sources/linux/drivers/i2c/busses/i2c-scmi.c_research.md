# Research: sources/linux/drivers/i2c/busses/i2c-scmi.c

## Purpose
This file implements an SMBus adapter backed by ACPI SMBus Control Method Interface methods. Instead of direct hardware access, SMBus transactions are evaluated through ACPI methods such as `_SBR` and `_SBW`.

## Important APIs/Data Structures
`struct smbus_methods_t` names the ACPI info/read/write methods. `struct acpi_smbus_cmi` stores the ACPI handle, adapter, capability bits, and selected method naming convention. `acpi_smbus_cmi_algorithm` exposes `.smbus_xfer` and `.functionality`. ACPI status and protocol constants translate between CMI status packages and Linux errno/SMBus operation types.

## Control Flow
Probe allocates CMI state, gets the ACPI handle and method names from match data, walks one namespace level for methods, records capabilities, requires the info method, initializes an HWMON-class SMBus adapter, and registers it. `acpi_smbus_cmi_access()` maps the requested SMBus size to a CMI protocol, builds ACPI input objects, evaluates the read or write method, validates the returned package, converts the status code to Linux errors, and copies returned byte/word/block data into `union i2c_smbus_data`. Remove unregisters the adapter and frees state.

## Dependencies
The driver depends on ACPI namespace/evaluate APIs, platform-driver ACPI matching, the Linux I2C SMBus algorithm interface, and heap allocation. It does not manipulate clocks, interrupts, MMIO, or platform I/O resources.

## Integration Points
ACPI IDs include `SMBUS01`, IBM HID with nonstandard method names, and Microsoft HID. Adapter functionality is derived from discovered read/write methods. The adapter name includes the platform device name and is registered with `i2c_add_adapter()`.

## Risks
Firmware controls all actual bus behavior, so incorrect ACPI packages or method omissions cause `-EIO`/`-ENODEV`. Return buffer validation is strict but one block-read invalid-length branch returns before freeing the ACPI buffer, making that path notable. Capabilities are method-presence based rather than transaction-tested. IBM naming compatibility increases method-selection complexity.

## Test/Build Signals
Build registration is `module_platform_driver(smbus_cmi_driver)` with `MODULE_DEVICE_TABLE(acpi, acpi_smbus_cmi_ids)`. Tests should mock or exercise ACPI packages for quick, byte, byte-data, word-data, and block-data reads/writes; missing `_SBI`; missing read/write capability; busy, timeout, DNAK, and unknown status values; invalid package types; and IBM method names.
