# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_acpi.c

## Purpose
This file implements the ACPI transport for UCSI devices, typically exposed as `PNP0CA0`. It maps a firmware-provided shared memory region and uses ACPI `_DSM` methods to notify firmware about UCSI reads and writes.

## Important APIs and Data Structures
`struct ucsi_acpi` stores the device, UCSI core instance, mapped operation region base, LG Gram bogus-event state, DSM GUID, and last command. `ucsi_acpi_ops` implements standard UCSI memory-region reads and async control. `ucsi_gram_ops` wraps sync control to filter a known LG Gram bogus connector-change pattern.

The `_DSM` UUID is `6f8398c2-7ca4-11e4-ad36-631042b5008f`; function 1 is write and function 2 is read.

## Control Flow
Probe defers if ACPI dependencies are unmet, maps the memory resource, parses the DSM GUID, selects default or DMI-quirked ops, creates a UCSI core instance, installs an ACPI device notify handler, and registers the UCSI core. Reads either copy directly from the mapped region or first evaluate the read DSM for version/polling. Control writes copy the command into `UCSI_CONTROL`, remember it, and evaluate the write DSM.

ACPI notifications read CCI from the mapped region and call `ucsi_notify_common()`. Resume calls `ucsi_resume()` to restore notifications and recheck connectors.

## Dependencies
The file depends on platform devices, ACPI device resources and notifications, ACPI DSM evaluation, DMI matching, memory remapping, and the UCSI core API.

## Integration Points
The platform driver matches ACPI ID `PNP0CA0`. Its operation table plugs into `ucsi_create()`. The LG Gram DMI quirk detects specific LG systems and clears a bogus change event after partner source PDO reads trigger an invalid connector status change.

## Risks
The transport assumes the ACPI memory resource layout matches UCSI offsets. DSM failures block reads or writes. Notify ordering matters because command completions and connector changes are delivered through CCI. The LG Gram quirk mutates returned connector status and must remain narrowly matched.

## Test and Build Signals
Build requires `CONFIG_UCSI_ACPI` and ACPI support. Runtime signals include successful `PNP0CA0` probe, mapped memory resource, installed notify handler, UCSI core registration, connector notifications through ACPI events, correct resume recovery, and absence of bogus LG Gram change loops on matched hardware.
