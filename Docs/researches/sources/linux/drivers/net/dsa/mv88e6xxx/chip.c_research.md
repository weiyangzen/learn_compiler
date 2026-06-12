# Research: sources/linux/drivers/net/dsa/mv88e6xxx/chip.c

## Purpose

`chip.c` is the main Marvell 88E6xxx DSA switch driver implementation. It binds an MDIO device to a detected or matched switch model, selects the model-specific operation table, resets and initializes the switch, registers the DSA switch, and implements most DSA callbacks for ports, bridges, VLANs, FDB/MDB entries, LAGs, phylink, ethtool, devlink, PTP timestamping, TC flower policy offload, interrupts, and MDIO child buses.

The file is both the generic orchestration layer and the model capability matrix. Generic code calls through `chip->info->ops` for chip-family register differences, while the large `mv88e6xxx_table[]` describes supported model limits such as port count, VID/SID range, database count, internal PHY layout, GPIO count, interrupt count, PVT/TCAM/PTP support, tag support, and which operation table applies.

## Important APIs/Data Structures

The public functions implemented here and declared in `chip.h` are `mv88e6xxx_read()`, `mv88e6xxx_write()`, `mv88e6xxx_wait_mask()`, `mv88e6xxx_wait_bit()`, `mv88e6xxx_default_mdio_bus()`, and `mv88e6xxx_vtu_walk()`. They provide locked register I/O, polling helpers, access to the default MDIO bus, and a VTU iterator used by other driver modules.

The central private state is `struct mv88e6xxx_chip`, populated by `mv88e6xxx_alloc_chip()` and then filled during probe and setup. `chip.c` relies on fields such as `info`, `tag_protocol`, `ds`, `reg_lock`, SMI/PHY bus operations, MDIO bus list, IRQ state, PTP state, per-port state, devlink regions, MST list, FID bitmap, and TCAM entry list.

The DSA-facing API is `mv88e6xxx_switch_ops`, a `struct dsa_switch_ops` with callbacks for setup/teardown, port setup, phylink capabilities, stats, MTU, EEPROM, register dumps, RX flow classification, ageing, bridge joins/leaves, STP/MST, VLANs, FDB/MDB, mirroring, cross-chip bridge events, hardware timestamping, flower rules, devlink, and LAG operations. `mv88e6xxx_phylink_mac_ops` provides phylink MAC callbacks for PCS selection, MAC preparation/configuration/finish, and link up/down.

The model layer is represented by many `static const struct mv88e6xxx_ops` instances and one `static const struct mv88e6xxx_info mv88e6xxx_table[]`. Each ops table points to helper functions from adjacent register modules, while each info entry provides static model data and a pointer to the right ops table. `mv88e6xxx_lookup_info()` maps a detected product number to an info entry.

The hardware tables managed in this file include `struct mv88e6xxx_vtu_entry` for VLAN Translation Unit entries, `struct mv88e6xxx_stu_entry` for Spanning Tree Unit entries, `struct mv88e6xxx_atu_entry` for Address Translation Unit entries, `struct mv88e6xxx_mst` for software MSTI-to-SID mappings, and `struct mv88e6xxx_policy` for ethtool RX classification policies.

## Control Flow

Probe starts in `mv88e6xxx_probe()`. It accepts either device tree match data or platform data, allocates a chip, stores the compatible model info, optionally toggles the reset GPIO, detects the addressing mode and actual chip identity, chooses DSA or EDSA tagging, initializes PHY state, reads optional EEPROM length, resets the switch, sets up G1/G2 and ATU/VTU problem interrupts or polling, and finally calls `mv88e6xxx_register_switch()`.

DSA setup begins in `mv88e6xxx_setup()`. It registers internal and external MDIO buses, stores `ds` in the chip, adjusts bridge capacity for PVT-capable topologies, takes `reg_lock`, applies setup errata, caches port C mode values, flushes VTU/STU state, configures every active port, initializes IRL, switch MAC, PHYs, PVT, ATU, broadcast entries, POT, RMU, reserved management trapping, trunks, device mapping, priorities, PTP/hwtstamp, stats, and TCAM. Devlink resources, parameters, and global regions are set up after dropping `reg_lock` to avoid lock-order problems.

Port setup is handled by `mv88e6xxx_setup_port()`. It initializes the per-port structure, finds firmware-node metadata and SFP presence, configures LEDs, forces MAC defaults, writes port control registers, selects normal/DSA/EDSA frame mode, enables unicast and multicast flooding, sets upstream and CPU egress ports, configures policy trapping for downstream ports, sets 802.1Q mode, installs the standalone and bridged private VLANs, configures jumbo size, learning vector, rate controls, pause limits, learn limits, priority override, TCAM, tag remap, message port behavior, FID, port VLAN map, and default VLAN register.

Phylink capability flow is model-specific. `mv88e6xxx_get_caps()` locks registers, calls the selected `phylink_get_caps` callback, and augments internal PHY ports with `INTERNAL` and `GMII`. The phylink MAC callbacks then coordinate interface changes: prepare may force links down for in-band mode, config programs RGMII delay or C mode, finish restores unforced link behavior when appropriate, and link up/down synchronizes speed, duplex, pause, and forced state depending on whether the PPU updates the port.

VLAN/FDB control flows through VTU and ATU helpers. `mv88e6xxx_port_vlan_add()` validates hardware VLAN ownership, joins or creates a VTU entry, allocates a FID through `mv88e6xxx_atu_new()`, updates PVID state, and records the FID in `fid_bitmap`. Deletion flushes pending DSA work, removes the port from the VTU, releases MST/SID state if the VLAN becomes invalid, clears the FID bitmap, and removes ATU entries for that FID and port. FDB add/delete translate VID to FID and then load or purge ATU entries.

Bridge and cross-chip forwarding are programmed through port VLAN maps and the Port VLAN Table. `mv88e6xxx_port_vlan()` computes allowed local egress ports for a source device/port or virtual bridge. `mv88e6xxx_bridge_map()`, `mv88e6xxx_pvt_map()`, and `mv88e6xxx_map_virtual_bridge_to_pvt()` remap local and remote bridge members so DSA topologies and software bridge numbers are reflected in hardware isolation.

Removal is the reverse path. `mv88e6xxx_remove()` unregisters the DSA switch, frees problem IRQs, frees G2 and G1 or polling IRQ resources, and destroys PHY state. DSA teardown additionally removes devlink integration, hwtstamp/PTP state, TC flower state, and MDIO buses.

## Dependencies

The file depends on Linux networking and driver frameworks: DSA (`struct dsa_switch_ops`, bridge/VLAN/FDB/MDB/LAG callbacks), phylink, MDIO, IRQ domains and threaded IRQs, kthreads for interrupt polling, GPIO descriptors for reset, device tree and firmware nodes, ethtool stats/RX NFC/EEPROM APIs, switchdev bridge and MST objects, devlink helpers, PTP and hardware timestamping helpers, and kernel locking/list/IDR/bitmap primitives.

Within the mv88e6xxx driver, this file depends on `chip.h` plus the local modules included at the top: `devlink.h`, `global1.h`, `global2.h`, `hwtstamp.h`, `phy.h`, `port.h`, `ptp.h`, `serdes.h`, `smi.h`, `tcam.h`, and `tcflower.h`. The operation tables reference many functions from those modules, but `chip.c` keeps the model dispatch and sequencing.

## Integration Points

The primary integration point with the kernel is `mdio_module_driver(mv88e6xxx_driver)`, which registers an MDIO driver named `mv88e6085` with OF compatibles for `marvell,mv88e6085`, `marvell,mv88e6190`, and `marvell,mv88e6250`. The probe path also supports platform data via `struct dsa_mv88e6xxx_pdata`.

The DSA integration point is `dsa_register_switch()` in `mv88e6xxx_register_switch()`. The registered `dsa_switch` carries the ops table, phylink MAC ops, port count, ageing limits, LAG ID count, and private chip pointer. After this point, DSA calls back into this file for switch lifecycle, port lifecycle, bridge/VLAN/FDB/MDB/LAG changes, ethtool operations, timestamping, and devlink operations.

The hardware integration point is the SMI/MDIO register path. `mv88e6xxx_read()` and `mv88e6xxx_write()` assert that `reg_lock` is held before delegating to `mv88e6xxx_smi_read()` and `mv88e6xxx_smi_write()`. Internal and external child MDIO buses are created through `mv88e6xxx_mdios_register()`, with MDIO read/write callbacks calling the selected PHY access ops under the same register lock.

Interrupt integration has two modes. If a parent IRQ is available, `mv88e6xxx_g1_irq_setup()` creates a nested IRQ domain and requests a threaded parent handler. If no IRQ is available, `mv88e6xxx_irq_poll_setup()` creates the same G1 IRQ domain but services it periodically using a kthread worker.

## Risks

Register locking is a high-risk contract. Most direct hardware operations assume `reg_lock` is already held, and `mv88e6xxx_read()`/`write()` actively diagnose missing locks. IRQ setup intentionally drops the lock around `request_threaded_irq()`, while devlink setup is intentionally done after unlocking; changing these areas can introduce deadlocks.

Model data and ops tables must remain consistent. A wrong `num_ports`, base address, IRQ count, `max_vid`, `max_sid`, PVT flag, TCAM address, internal PHY offset, or operation callback can produce invalid register accesses, broken topology isolation, missing capabilities, or unsupported DSA callbacks being exposed as if they worked.

VLAN, FID, ATU, and STU state are tightly coupled. `mv88e6xxx_atu_new()` relies on the software FID bitmap, special FIDs for standalone and VLAN-unaware bridge modes are created early during port setup, and VLAN deletion flushes DSA work before removing VTU state because FDB deletion depends on the VTU-to-FID mapping.

Topology isolation depends on DSA metadata and PVT programming. Incorrect virtual bridge mapping, bridge number handling, LAG translation, or port VLAN maps can leak traffic between standalone ports, bridges, or switches in a multi-chip tree.

Phylink handling is chip-family specific and sensitive to auto-media and PPU behavior. Mistakes in supported interface sets, C mode writes, or forced/unforced link transitions can leave ports stuck down or advertise unsupported modes.

## Test/Build Signals

Build signals include successful compilation of the driver with the referenced local headers and operation callbacks, no missing members in `struct dsa_switch_ops` or `struct phylink_mac_ops`, and valid OF match table references into `mv88e6xxx_table[]`. Because this file is callback-heavy, compile errors often expose signature drift against DSA, phylink, MDIO, ethtool, PTP, or devlink APIs.

Runtime setup signals are kernel log messages from detection, reset, MDIO bus registration, IRQ setup, port setup, and explicit `dev_err()` paths such as invalid ports, failed port status reads, failed MAC/PCS configuration, failed ATU/VTU flushing, failed bridge remapping, or MDIO registration failure.

Functional signals include DSA switch registration, visible user ports, working internal PHY MDIO access, correct tag protocol selection, successful VLAN add/delete and FDB dump behavior, phylink link transitions, ethtool stats population, PTP/hwtstamp availability on supported chips, devlink resources/regions, and interrupt or polling delivery for G1/G2/ATU/VTU events.
