# Research: sources/linux/drivers/platform/chrome/cros_ec_lpc.c

## Purpose
This file implements the LPC transport for the ChromeOS EC core, including standard LPC I/O, memory-mapped access, and Microchip MEC access through helper functions. It also handles ACPI notifications for EC MKBP events, panic reports, and wake events.

## Important APIs/Data Structures
`struct lpc_driver_data` carries DMI/ACPI quirks such as remapped memory base, alternate ACPI id, and AML mutex name. `struct cros_ec_lpc` stores the memmap base, optional MMIO mapping, ACPI fixed-memory resource, and read/write function pointers. Transfer functions include `cros_ec_pkt_xfer_lpc()`, `cros_ec_cmd_xfer_lpc()`, and `cros_ec_lpc_readmem()`.

## Control Flow
Init checks for an ACPI device or DMI match, registers the platform driver, and creates a platform device for DMI-only systems. Probe applies quirks, discovers ACPI resources, selects direct MMIO or LPC/MEC read/write functions, detects the EC memmap id, reserves I/O regions, allocates a core EC device, wires transfer callbacks, discovers optional IRQ, registers the EC core, and installs an ACPI notify handler. LPC transfers write request buffers/args, trigger the host command register, poll for busy clear, validate result and checksum, and return received bytes.

## Dependencies
The driver depends on ACPI, DMI, x86 I/O ports, optional MMIO mapping, Chrome EC core/protocol helpers, reboot/hardware-protection APIs, PM callbacks, and `cros_ec_lpc_mec.h`.

## Integration Points
It binds to ACPI IDs `GOOG0004` and `FRMWC004`, plus a DMI table for Chromebooks and Framework laptops. It registers with the shared Chrome EC core and exposes direct readmem support to consumers such as the chardev ioctl path.

## Risks
Hardware detection uses EC memmap signature reads and fallback between MEC and non-MEC paths; incorrect resource reservations or quirks can block probe. ACPI panic notifications trigger a shutdown path, so false positives have severe effects. Probe is forced synchronous because ACPI child devices race on driver data, indicating fragile ordering.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_LPC` and `HAS_IOPORT`; it links with `cros_ec_lpc_mec.o` through the Makefile. Runtime validation should cover ACPI and DMI probe paths, MEC and non-MEC access, protocol v2/v3 transfers, readmem, ACPI MKBP/panic/wake notifications, and PM stage callbacks.
