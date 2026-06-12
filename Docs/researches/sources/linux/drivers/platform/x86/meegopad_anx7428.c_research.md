# Research: sources/linux/drivers/platform/x86/meegopad_anx7428.c

## Purpose
This I2C driver powers on the Analogix ANX7428 Type-C crosspoint switch used in MeeGoPad T8/T9 style Cherry Trail systems where BIOS leaves the chip off.

## Important APIs/Data Structures
The file defines ANX7428 register addresses, status bits, ACPI GPIO mappings for enable/reset GPIOs, a DMI whitelist, and an I2C probe routine. The ACPI ID is `ANXO7418`, despite hardware being ANX7428.

## Control Flow
Probe checks the DMI whitelist unless `force` is set. It installs ACPI GPIO mappings, asserts the enable GPIO high, delays, deasserts reset low according to requested polarity, polls `TX_STATUS` until `OCM_STARTUP` is set, then reads vendor and device IDs for debug logging.

## Dependencies
It depends on I2C SMBus access, ACPI GPIO mapping, GPIO descriptors, DMI, delays, and `read_poll_timeout()`.

## Integration Points
The driver binds as an I2C ACPI device and only powers/configures the ANX7428 enough for autonomous USB-C/DP switching. It does not expose role-control or alternate-mode interfaces.

## Risks
The driver intentionally avoids unknown boards unless forced because GPIO sequencing is board-specific. The ACPI ID mismatch is documented but can confuse matching. Poll timeout indicates the on-chip microcontroller did not start, leaving Type-C functionality unavailable.

## Test/Build Signals
Build signals include I2C, ACPI, DMI, and GPIO APIs. Runtime tests should verify DMI matching, GPIO sequencing, OCM startup polling, and vendor/device ID reads.
