# Research: sources/linux/drivers/xen/xen-pciback/conf_space.c

## Purpose
This file implements the virtual PCI configuration-space overlay for Xen pciback. It filters frontend reads/writes so guest driver domains cannot freely modify host PCI resources, interrupts, or sensitive registers.

## Important APIs and Data Structures
Public APIs include `xen_pcibk_config_read()`, `xen_pcibk_config_write()`, `xen_pcibk_get_interrupt_type()`, config field add/free/reset/init helpers, and generated direct PCI config access wrappers. `struct config_field_entry` instances are kept in each device's `dev_data->config_fields`. The global `xen_pcibk_permissive` module parameter can allow otherwise unhandled writes.

## Control Flow
Device init initializes the config-field list, adds header fields, adds capability fields, then registers quirks. Reads fetch the real PCI value, walk overlapping virtual fields, read their override values, and merge them into the returned value. Writes walk overlapping virtual fields, merge partial writes into field-sized values, and call field-specific handlers. If no field handles a write, the write is denied unless device or global permissive mode is enabled. Free/reset helpers invoke field release/reset/clean callbacks.

## Dependencies
The file depends on Linux PCI config accessors, pciback device data from `pciback.h`, the config field definitions from `conf_space.h`, and duplicate/quirk support from `conf_space_quirks.h`.

## Integration Points
Pciback Xenbus/frontend request handling calls these read/write helpers when a driver domain accesses PCI config space. Header, capability, and quirk modules register the field handlers that define the policy.

## Risks
Partial overlapping reads/writes rely on correct `merge_value()` offset math. Unhandled writes are read-only by default, but permissive mode weakens isolation. Duplicate fields are silently ignored, which can hide quirk/header conflicts. Dynamic fields require correct `clean` callbacks to avoid leaking field memory. Interrupt type detection reads raw MSI/MSI-X bits because guest writes may bypass normal PCI core state.

## Test and Build Signals
Build requires pciback core, PCI, and the config-space helper headers. Runtime signals include correct lspci-style reads from a guest, denied writes to protected registers, expected behavior with per-device/global permissive mode, correct MSI/MSI-X/INTx type reporting, and clean field teardown on device removal.
