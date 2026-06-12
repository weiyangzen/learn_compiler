# Research: sources/linux/drivers/net/dsa/mv88e6xxx/port.c

## Purpose

This file implements Marvell 88E6xxx per-port register programming. It is the main helper layer for changing link forcing, RGMII delay, speed/duplex, CMODE, bridge state, VLAN/FID/PVID state, flooding, mirroring, policy handling, EtherType handling, TCAM enablement, priority remapping, LED-related port register constants through the header, and several chip-family-specific quirks.

## Important APIs and Data Structures

- `mv88e6xxx_port_read()`, `mv88e6xxx_port_write()`, and `mv88e6xxx_port_wait_bit()` translate a logical port into `chip->info->port_base_addr + port` and call the generic register helpers.
- Link and MAC helpers include `mv88e6xxx_port_set_link()`, `mv88e6xxx_port_sync_link()`, `mv88e6185_port_sync_link()`, and family-specific `*_port_set_speed_duplex()` variants.
- CMODE helpers include `mv88e6341_port_set_cmode()`, `mv88e6390_port_set_cmode()`, `mv88e6390x_port_set_cmode()`, `mv88e6393x_port_set_cmode()`, and `*_port_get_cmode()`.
- Bridge/VLAN helpers include `mv88e6xxx_port_set_state()`, `mv88e6xxx_port_set_vlan_map()`, `mv88e6xxx_port_get_fid()`, `mv88e6xxx_port_set_fid()`, `mv88e6xxx_port_get_pvid()`, `mv88e6xxx_port_set_pvid()`, and `mv88e6xxx_port_set_8021q_mode()`.
- Policy and monitor helpers include `mv88e6352_port_set_policy()`, `mv88e6393x_port_set_policy()`, `mv88e6xxx_port_set_mirror()`, `mv88e6393x_set_egress_port()`, and `mv88e6393x_port_set_upstream_port()`.
- State is stored or cached through `struct mv88e6xxx_chip`, especially `chip->info`, `chip->info->ops`, `chip->ports[port].cmode`, and port mirror flags.

## Control Flow

Most operations follow a read/modify/write pattern: read a port register, mask out the target field, validate user or phylink input, write the new value, and optionally log with `dev_dbg()`. Speed/duplex control first maps Linux speed/duplex values to hardware bits, then applies family-specific restrictions before writing `MV88E6XXX_PORT_MAC_CTL`. CMODE handling translates `phy_interface_t` to hardware CMODE values, avoids redundant writes unless forced, and updates the cached `chip->ports[port].cmode`.

Port bridge state translates Linux bridge states into the two-bit `PortState` field. VLAN/FID/PVID helpers split FID bits between registers `0x06` and `0x05` when the chip has more than 16 databases. 6393x policy/EPC paths use indirect pointer/data registers, while older families use direct policy or EtherType registers. Priority remapping loops program fixed direct mappings for ingress and egress PCP tables.

## Dependencies

The file depends on Linux bridge, phylink, PHY interface, string choice, and bitfield APIs. Internal dependencies are `chip.h`, `global2.h`, `port.h`, and `serdes.h`. It calls generic register primitives such as `mv88e6xxx_read()`, `mv88e6xxx_write()`, `mv88e6xxx_wait_bit()`, `mv88e6xxx_g2_write()`, and hidden-register helpers declared in `port.h`.

## Integration Points

These helpers are consumed by chip operation tables and DSA/phylink setup paths outside this file. They provide the implementation behind per-chip `mv88e6xxx_ops` callbacks for link, speed, CMODE, VLAN, flooding, lock, mirror, CPU destination, and policy behavior. TC flower and TCAM support integrate through `mv88e6xxx_port_enable_tcam()`.

## Risks

Register fields differ significantly by chip family, so using the wrong family helper can silently program invalid speeds or CMODEs. Some helpers write split fields across multiple registers; partial failures can leave mixed FID or policy state. CMODE caching must stay synchronized with hardware for SerDes lane selection. Indirect 6393x policy/EPC writes depend on correct pointer construction and readiness waits. The hidden-register path for 6341 CMODE writability is errata-sensitive.

## Test and Build Signals

This file is built as part of the `mv88e6xxx` DSA driver. Useful validation signals are successful kernel compilation with the driver enabled, phylink link-mode negotiation tests across supported chip families, bridge VLAN/FID/PVID operations, mirroring and trap configuration, jumbo MTU configuration, and hardware smoke tests for 6393x policy/EPC paths. There are no local unit tests in this file.
