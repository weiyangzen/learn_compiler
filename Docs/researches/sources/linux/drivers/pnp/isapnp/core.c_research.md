# Research: sources/linux/drivers/pnp/isapnp/core.c

## Purpose
This file implements the ISA Plug and Play protocol: isolation of cards on legacy I/O ports, parsing ISA PnP resource streams, creating PNP cards/devices, and reading/writing logical-device resources.

## Important APIs/data structures
- Module/boot parameters include `isapnp_disable`, `isapnp_rdp`, `isapnp_reset`, and `isapnp_verbose`.
- Low-level helpers access ISA PnP index/write/read ports (`_PIDXR`, `_PNPWRP`, selected RDP).
- Tag constants describe ISA PnP small and large resource items.
- `isapnp_protocol` provides PNP callbacks `get`, `set`, and `disable`.
- Exported compatibility/config APIs include `isapnp_present()`, `isapnp_cfg_begin()`, `isapnp_cfg_end()`, `isapnp_read_byte()`, and `isapnp_write_byte()`.

## Control flow
`isapnp_init()` reserves the write port, registers the protocol, selects or isolates a read data port, assigns card select numbers, builds the device list, initializes procfs, and reports discovered cards. Isolation sends the ISA PnP key, scans safe RDP ports, reads serial-isolation bit pairs/checksum, and assigns CSNs. Device-list construction wakes each CSN, reads the card header, allocates a card, parses card/logical-device tags into `pnp_option` lists, and registers the card. Runtime `get` reads activation and configuration registers into PNP resources; `set` writes selected resources and activates the logical device; `disable` deactivates it.

## Dependencies
The file depends on ISA I/O port access, region reservation, delay APIs, the PNP core/card/resource APIs, ISA PnP public headers, and optional PPC legacy I/O checks.

## Integration points
The protocol registers with the PNP core and exports legacy ISA PnP access helpers. Parsed resources feed the common PNP manager, sysfs interface, and driver matching paths. Boot parameters `noisapnp` and `isapnp=` control runtime probing.

## Risks
Legacy port probing can hang or disturb hardware; the code avoids NE2000 probe spaces but still touches ISA ports. Resource parsing must maintain stream alignment even for malformed tags. `isapnp_set_resources()` notes that 32-bit memory resources are not handled properly. Configuration access is serialized by `isapnp_cfg_mutex`, and callers must pair begin/end correctly.

## Test/build signals
Build requires `CONFIG_ISAPNP`. Runtime signals include scan logs, detected card count, successful creation of PNP cards/devices, and working activation/deactivation through the PNP manager. Boot tests should cover `noisapnp`, explicit `isapnp=rdp,reset,verbose`, and procfs register reads when enabled.
