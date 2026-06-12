# Research: sources/linux/drivers/net/dsa/mv88e6xxx/chip.h

## Purpose

`chip.h` is the private central definition header for the Marvell 88E6xxx DSA switch driver. It defines the shared model taxonomy, capability metadata, hardware table entry formats, per-port and per-chip driver state, operation-vector interfaces, helper predicates, locking helpers, and exported prototypes used by `chip.c` and the adjacent mv88e6xxx driver modules.

The header’s main role is to make the generic switch orchestration code independent from individual chip-family register implementations. Static model data in `struct mv88e6xxx_info` describes what exists on a chip, while `struct mv88e6xxx_ops` and its subordinate ops structures describe how to operate that hardware.

## Important APIs/Data Structures

The model identifiers are `enum mv88e6xxx_model` and `enum mv88e6xxx_family`. The model enum indexes the info table in `chip.c`; the family enum groups related silicon for shared behavior, quirks, and fallback identifiers. `enum mv88e6xxx_edsa_support` captures unsupported, undocumented, and supported EDSA tag levels.

`struct mv88e6xxx_info` is the static capability record for a switch model. Important fields include product number, display name, database/MAC/port/internal-PHY counts, GPIO and TCAM counts, VID and SID limits, register base addresses, ageing coefficient, interrupt counts, statistics type, PVT support, invalid port mask, multi-chip and dual-chip addressing flags, EDSA support, ATU move port mask, PTP support, internal PHY offset, and the model’s `struct mv88e6xxx_ops` pointer.

Hardware table formats are represented by `struct mv88e6xxx_atu_entry`, `struct mv88e6xxx_vtu_entry`, and `struct mv88e6xxx_stu_entry`. They carry ATU state/trunk/port vector/MAC, VTU VID/FID/SID/valid/policy/member/state arrays, and STU SID/valid/state arrays. These structures are the common data contracts between generic VLAN/FDB/MST code and chip-specific global register accessors.

`struct mv88e6xxx_port` stores per-port runtime state: back-pointer to the chip, port index, firmware node, bridge PVID, SERDES stats, ATU/VTU violation counters, current interface and C mode, mirror flags, devlink region, PCS private data, LED class devices, fiber flag, and MacAuth bypass flag.

`struct mv88e6xxx_chip` is the driver’s main runtime state. It holds the selected model info, current DSA tag protocol, `struct dsa_switch`, device pointer, register mutex, SMI and PHY bus ops, parent bus and switch address, PPU state, statistics mutex, reset GPIO, EEPROM length, MDIO bus list, policy IDR, G1/G2 IRQ state and names, IRQ polling worker, GPIO shadow data, PTP timecounter/cyclecounter/work/pins, monitor ports, per-port timestamping state, port array, devlink regions, MST list, FID bitmap, and TCAM entry list.

`struct mv88e6xxx_ops` is the largest API surface. It groups optional model operations for setup errata, priority maps, IRL, EEPROM, switch MAC, PHY Clause 22/45 access, POT, PPU, reset hooks, MAC link control, RGMII delay, speed/duplex/pause, port mode and policy controls, flooding, EtherType, jumbo size, egress rate limiting, message/upstream/CPU/egress/cascade ports, stats, watchdog IRQs, management trapping, SERDES, ATU hash, VTU/STU access, GPIO, AVB/PTP, RMU, phylink capabilities, PCS selection, max frame size, TCAM enablement, and TCAM operations.

Subordinate operation vectors include `struct mv88e6xxx_bus_ops` for low-level read/write/init, `struct mv88e6xxx_irq_ops` for interrupt action/setup/free, `struct mv88e6xxx_gpio_ops` for GPIO data/direction/pin control, `struct mv88e6xxx_avb_ops` for port/global PTP and TAI register access, `struct mv88e6xxx_ptp_ops` for PTP clock and timestamp controls, `struct mv88e6xxx_pcs_ops` for phylink PCS lifecycle and selection, and `struct mv88e6xxx_tcam_ops` for TCAM add/flush.

The header also defines TCAM data structures: `struct mv88e6xxx_tcam_key`, `struct mv88e6xxx_tcam_action`, and `struct mv88e6xxx_tcam_entry`, with a fixed 96-byte match/mask area, source port vector fields, destination port vector action fields, cookie, priority, and hardware index.

## Control Flow

The header itself is declarative, but it establishes the control flow used by the driver. Probe and setup code select a `struct mv88e6xxx_info`, store it in `chip->info`, and then use inline predicates such as `mv88e6xxx_has_stu()`, `mv88e6xxx_has_pvt()`, `mv88e6xxx_has_lag()`, and `mv88e6xxx_has_tcam()` to decide which initialization branches to run.

Most feature operations follow the same pattern: generic code checks a capability or callback pointer in `chip->info` or `chip->info->ops`, then calls the model-specific implementation under `chip->reg_lock`. Return values such as `-EOPNOTSUPP` distinguish absent hardware support from real failures.

Register access flow is centered on `mv88e6xxx_reg_lock()` and `mv88e6xxx_reg_unlock()`, simple inline wrappers around `mutex_lock()` and `mutex_unlock()` for `chip->reg_lock`. The prototypes for `mv88e6xxx_read()`, `mv88e6xxx_write()`, and polling helpers make this lock discipline visible to all modules using the central register accessors.

VTU iteration is exposed through `mv88e6xxx_vtu_walk()`, which accepts a callback taking the chip, a const VTU entry, and private data. This creates a reusable traversal shape for features that must apply work across all valid VLANs, such as broadcast synchronization or FDB dumping.

## Dependencies

The header depends on Linux kernel infrastructure headers for IDR allocation, VLAN limits, IRQs, GPIO consumers, kthreads, LEDs, PHYs, firmware properties, PTP clocks, timecounters, and DSA. It also uses common kernel and networking types such as `struct device`, `struct mii_bus`, `struct mutex`, `struct work_struct`, `struct timer_list`, `struct list_head`, `DECLARE_BITMAP`, `struct net_device`, `struct sk_buff`, `struct ethtool_rx_flow_spec`, `struct phylink_config`, `struct phylink_pcs`, `struct cyclecounter`, and `struct timecounter`.

The header deliberately forward-declares many mv88e6xxx-local structures and operation vectors before defining cross-references. This keeps the central chip state available to modules that implement global, port, PHY, PTP, SERDES, TCAM, and devlink behavior without requiring those modules to redefine the core state layout.

Constants such as `EDSA_HLEN`, `MV88E6XXX_N_FID`, `MV88E6XXX_N_SID`, `MV88E6XXX_FID_STANDALONE`, `MV88E6XXX_FID_BRIDGED`, PVT limits, and `MV88E6XXX_MAX_GPIO` are shared assumptions used by setup, VLAN/FID allocation, bridge isolation, PTP pin configuration, and MTU calculations.

## Integration Points

`chip.h` integrates `chip.c` with the rest of the mv88e6xxx driver by publishing the central structures and callback contracts. Adjacent implementation files can operate on the same `struct mv88e6xxx_chip`, inspect model capabilities through inline helpers, and provide functions that populate the ops tables in `chip.c`.

The DSA integration is visible through `struct mv88e6xxx_chip::ds`, per-port arrays sized by `DSA_MAX_PORTS`, `struct dsa_switch` references, and VLAN/STU member arrays also sized by `DSA_MAX_PORTS`. The header models hardware resources in terms DSA can consume: ports, bridges, VLAN membership, FDB databases, LAG capability, PTP, devlink, and phylink/PCS state.

The hardware abstraction integration is `struct mv88e6xxx_ops`. Register-specific modules implement callbacks; the generic driver calls those callbacks based on `chip->info->ops`. This lets one generic DSA implementation support many switch models and families with different register layouts and feature sets.

External kernel subsystem integration is embedded in the state fields: IRQ domains for nested switch interrupts, `mii_bus` for PHY access, `gpio_desc` for reset and GPIO control, LED class devices for port LEDs, PTP clock structures for time synchronization, devlink regions for hardware snapshots, IDR for flow policies, and phylink PCS pointers for MAC/PCS negotiation.

## Risks

`struct mv88e6xxx_chip` is shared mutable state across setup, DSA callbacks, IRQ handling, MDIO callbacks, PTP work, and devlink operations. Adding fields or changing assumptions must preserve locking expectations, especially around `reg_lock`, `stats_mutex`, PTP timecounter reads, IRQ masks, and the MDIO list.

The operation vectors are intentionally sparse. Generic code must always check optional callbacks before calling them unless the selected model guarantees the callback. A missing callback can mean unsupported hardware, while an incorrect non-null callback can trigger writes to registers that do not exist on a model.

Array dimensions and hardware limits must agree. VTU/STU member arrays use `DSA_MAX_PORTS`, PVT constants assume 4-bit ports and 5-bit switches, `fid_bitmap` is sized for 4096 FIDs, SID handling uses 64 entries, and TCAM key storage uses a fixed 96-byte match space. Mismatches with model data can cause invalid programming or out-of-range assumptions in generic code.

Special values such as `MV88E6XXX_FID_STANDALONE`, `MV88E6XXX_FID_BRIDGED`, `MV88E6XXX_CASCADE_PORT_NONE`, `MV88E6XXX_CASCADE_PORT_MULTIPLE`, `LINK_UNFORCED`, `SPEED_UNFORCED`, and `DUPLEX_UNFORCED` are part of implicit control protocols. Accidentally treating them as ordinary numeric values can break bridge isolation or MAC link configuration.

Because the header exposes model and runtime internals broadly, local changes have a wide blast radius. Updating a structure layout, enum, callback signature, or inline helper can affect chip setup, global register modules, port code, PHY/MDIO code, PTP, SERDES, TCAM, devlink, and DSA callbacks.

## Test/Build Signals

Build signals include successful compilation of all mv88e6xxx modules that include this header, no missing forward declarations, no mismatched callback signatures in ops table initializers, and no type drift against DSA, phylink, MDIO, IRQ, GPIO, LED, PTP, ethtool, and devlink kernel APIs.

Runtime signals tied to this header include correct model detection and table selection, valid port counts and masks, stable register locking, successful MDIO bus registration, correct exposure of optional features such as STU, PVT, LAG, TCAM, GPIO, PTP, PCS, and EEPROM, and correct per-port state updates for C mode, interface mode, PVID, mirror flags, LEDs, timestamping, and MAB.

Feature validation should exercise chips with and without optional callbacks. Important cases are VLAN/STU support versus no-STU fallback, PVT and non-PVT bridge mapping, TCAM-capable and TCAM-less models, interrupt-driven and polling operation, internal and external MDIO buses, internal PHY offset handling, DSA versus EDSA tag selection, and models with invalid port masks.
