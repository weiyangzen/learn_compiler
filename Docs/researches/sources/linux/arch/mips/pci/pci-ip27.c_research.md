# Research: sources/linux/arch/mips/pci/pci-ip27.c

## Purpose
This file contains SGI IP27/IP29-specific PCI integration hooks. It primarily maps PCI buses to NUMA nodes and applies a final fixup for IOC3 devices on IP29 systems to enable the on-board Ethernet PHY.

## Important APIs/data structures
- `pcibus_to_node()`: returns the NUMA node (`nasid`) associated with a PCI bus by extracting the `bridge_controller`.
- `ip29_fixup_phy()`: device fixup callback for SGI IOC3 hardware.
- `DECLARE_PCI_FIXUP_FINAL(...)`: registers the final-stage fixup against SGI IOC3 devices.

## Control flow
When `CONFIG_NUMA` is enabled, `pcibus_to_node()` is available to consumers that need locality information for a PCI bus. During PCI fixup processing, `ip29_fixup_phy()` runs for matching SGI IOC3 devices. It obtains the bus node, bails unless the device is on module/node 1, reads the subsystem vendor/device ID, and if the IOC3 corresponds to the IP29 systemboard it writes a hub LED register value that implicitly enables the Ethernet PHY.

## Dependencies
- SGI SN platform headers for addresses, bridge-controller access, IOC3 subsystem IDs, and remote hub register writes.
- Linux PCI fixup infrastructure.

## Integration points
- Exports `pcibus_to_node()` for NUMA-aware consumers elsewhere in the SGI/MIPS stack.
- Relies on `BRIDGE_CONTROLLER(bus)` being initialized by SGI PCI host-bridge code.
- The IOC3 fixup complements enumeration performed by the xtalk/bridge-based PCI support files.

## Risks
- The hardware enable sequence is extremely platform-specific and encoded as a magic hub register write.
- Fixup behavior depends on precise subsystem ID matching; alternate firmware configurations could leave the PHY disabled.
- No recovery or verification is performed after the register poke.

## Test/build signals
- `pcibus_to_node()` is only built/exported with `CONFIG_NUMA`.
- Runtime confirmation is indirect: IOC3 Ethernet on the second IP29 module should function only if the final fixup executed on the correct subsystem ID.
