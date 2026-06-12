# Research: sources/linux/drivers/misc/mei/bus-fixup.c

## Purpose
This file applies MEI client bus fixups before firmware clients are exposed to drivers. It filters unsupported clients, renames or whitelists special services, retrieves firmware metadata, and handles NFC/PXP/GSC readiness hooks.

## Important APIs/Data Structures
It defines UUID constants for NFC info/HCI, watchdog, MKHI fixed clients, GSC MKHI, HDCP, PAVP, and wildcard matching. `struct mei_fixup` maps UUIDs to hook functions. Protocol-specific packed structures describe MKHI OS version, firmware version, graphics memory-ready commands, and NFC version replies.

## Control Flow
`mei_cl_bus_dev_fixup()` iterates `mei_fixups[]` and runs matching hooks. Generic hooks reject multi-connection clients unless whitelisted or vtag-enabled. MKHI hooks temporarily enable the client, send firmware-version or OS-version commands, and disable it. GSC fixups may send graphics memory-ready and update PXP mode. NFC fixup connects to the NFC info client, reads interface version, derives a radio name, and renames the exposed client.

## Dependencies
It depends on MEI client send/receive helpers, MEI bus enable/disable, MKHI protocol definitions, UUID helpers, and PCI IDs for the watchdog protocol version quirk.

## Integration Points
`bus.c` calls this during MEI client device setup. The resulting `do_match` flag and name determine whether a `mei_cl_device` is added and which client driver can bind.

## Risks
Fixups can perform firmware I/O during enumeration; failures may suppress device exposure. NFC logic temporarily unlocks the device mutex for blocking I/O, so state transitions must remain coordinated.

## Test/Build Signals
Signals include exposed or hidden MEI bus devices, firmware version fields populated in `mei_device`, renamed NFC devices, and PXP mode changes after GSC memory-ready.
