# Research: sources/linux/drivers/pnp/pnpbios/core.c

## Purpose
This file implements the PNPBIOS protocol driver: discovering a `$PnP` BIOS installation structure, registering a PNP protocol, enumerating BIOS device nodes, implementing resource get/set/disable callbacks, and polling docking events.

## Important APIs/data structures
- `pnp_bios_install` records the discovered BIOS installation structure; `pnp_bios_present()` tests it.
- `node_info` stores BIOS-reported node count and maximum node size.
- `pnpbios_protocol` provides PNP callbacks backed by BIOS node operations.
- `pnpbios_dont_use_current_config` avoids volatile/current BIOS calls on broken systems.
- `pnpbios_setup()` parses `pnpbios=` boot arguments.
- DMI table `pnpbios_dmi_table` disables known-broken BIOSes.

## Control flow
At `fs_initcall`, initialization checks boot/DMI/architecture disables and disables itself if ACPI PNP is active. It scans physical BIOS space from `0xf0000` to `0xffff0` for a valid `$PnP` structure, validates length/checksum/version, initializes BIOS-call selectors, reads node info, registers the protocol, starts procfs, and builds the device list. Device-list building repeatedly calls `pnp_bios_get_dev_node()`, inserts each node as a PNP device, parses node resources/options, sets capabilities from node flags, and registers the device. A later `device_initcall` starts a kernel thread polling docking status and invoking `/sbin/pnpbios dock` events.

## Dependencies
The file depends on x86 BIOS memory mapping, DMI, ACPI disable state, kthreads/freezer, usermode helper support, PNP core APIs, PNPBIOS low-level calls, and resource parsing from `rsparser.c`.

## Integration points
The protocol registers with the PNP core and sets `pnp_platform_devices = 1` after enumeration. Runtime resource operations call BIOS get/set node services and resource stream encoders. Procfs attachment is optional via `pnpbios_interface_attach_device()`.

## Risks
Legacy BIOS calls can crash systems, so DMI and ACPI gating are critical. The device-list loop guards against out-of-sequence node numbers to avoid infinite loops. Disabling resources zeros raw data streams and writes them back to firmware, which is inherently risky. Dock event handling uses a hard-coded `/sbin/pnpbios` userspace helper and polling thread.

## Test/build signals
On supported legacy systems, logs should show BIOS scan, version/entry details, node-info success, and reported/recorded node counts. `pnpbios=off` and DMI blacklist matches should disable the driver. With ACPI PNP enabled, logs should show PNPBIOS disabled by ACPI PNP.
