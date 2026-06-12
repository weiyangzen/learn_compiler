# Research: sources/linux/drivers/char/ipmi/ipmi_dmi.c

## Purpose
Decodes SMBIOS/DMI IPMI records and synthesizes platform devices or metadata so the OpenIPMI stack can auto-discover host-side IPMI interfaces. It also records DMI-derived slave addresses for later lookup by other discovery paths such as ACPI.

## Important APIs/Data Structures
- `struct ipmi_dmi_info`: linked-list node recording interface type, space/interface number, base address, and slave address.
- `dmi_add_platform_ipmi()`: translates DMI data into `struct ipmi_plat_data`, calls `ipmi_platform_add()`, and caches lookup info.
- `ipmi_dmi_get_slave_addr()`: exported helper for matching ACPI-discovered interfaces with a DMI-provided slave address.
- `dmi_decode_ipmi()`: parser for DMI type 38 IPMI records.

## Control Flow
- `scan_for_dmi_ipmi()` iterates all DMI devices of IPMI type and passes each header to `dmi_decode_ipmi()`.
- The decoder distinguishes SSIF vs SI transports, interprets old and new SMBIOS encodings, derives memory-vs-I/O space, register spacing, IRQ, and address odd-bit semantics, then calls `dmi_add_platform_ipmi()`.
- `dmi_add_platform_ipmi()` both stores lookup data in an internal linked list and attempts platform-device creation.

## Dependencies
- DMI subsystem, IPMI platform-data helpers, `ipmi_dmi.h`, and `ipmi_plat_data.h`.

## Integration Points
- Runs at `subsys_initcall`, before many drivers probe.
- Bridges firmware discovery to platform-device instantiation and to `ipmi_dmi_get_slave_addr()` consumers.

## Risks
- Firmware tables are often wrong; this file contains explicit compatibility workarounds for malformed SSIF address encoding and older SMBIOS behavior.
- The linked list of `ipmi_dmi_info` is append-only and intentionally persistent.
- `ipmi_platform_add()` failure only suppresses the instance count increment; cached DMI info may still exist.

## Test/Build Signals
- Build depends on `CONFIG_IPMI_DMI_DECODE`.
- Runtime logs flag invalid types, zero base addresses, invalid offsets, or allocation failures while still trying to preserve partial discovery where possible.
