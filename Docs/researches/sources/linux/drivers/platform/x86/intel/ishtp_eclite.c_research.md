# Research: sources/linux/drivers/platform/x86/intel/ishtp_eclite.c

## Purpose
This driver connects ACPI ECLite opregions to ECLite firmware running over Intel ISHTP/ISH. It lets AML read/write data through opregion spaces and invoke DSM events received from firmware.

## Important APIs/Data Structures
`struct ishtp_opregion_dev` stores opregion buffers, ISHTP client state, firmware client, ACPI device reference, read waitqueue, reset/event work items, link state, and a mutex. `struct ecl_message_header` encodes version, data type, request type, offset, length, and event. Opregion IDs are `0x9E` for data and `0x9F` for command.

## Control Flow
Probe allocates an ISHTP client, connects to the firmware GUID, finds ACPI device `INTC1035`, registers an RX callback, installs command/data address-space handlers, and clears ACPI dependencies. AML writes command fields; writing the command triggers ISHTP read or write. Read requests wait for a firmware response that copies payload into the data opregion. Firmware event messages schedule work that invokes an ACPI DSM function. Reset work tears down and reconnects the ISHTP client, then reinstalls opregions if needed.

## Dependencies
The file depends on ISHTP client APIs, ACPI opregion/address-space handlers, ACPI DSM evaluation, waitqueues, workqueues, mutexes, suspend state checks, and the `INTC1035` ACPI device.

## Integration Points
It registers an ISHTP client driver for UUID `6a19cc4b-d760-4de3-b14d-f25ebd0fbcd9` and uses ACPI DSM UUID `91d936a7-1f01-49c6-a6b4-72f00ad8d8a5`. Dependent ACPI battery, thermal, fan, or UCSI devices can probe once ECLite opregions are installed.

## Risks
Read/write bounds must protect the 384-byte opregion buffer. ISHTP link resets can race with ACPI accesses; `ish_link_ready` and the mutex mitigate this. Suspend deinitializes opregions except for S0 transitions. Timeout on firmware reads returns `-EIO`, which AML may surface as operation failure.

## Test/Build Signals
Build requires `CONFIG_INTEL_ISHTP_ECLITE` and ISH HID/ISHTP support. Runtime signals include successful ISHTP connection, installed opregion handlers, dependent ACPI devices probing after dependency clearing, data read/write success, and reset recovery logs.
