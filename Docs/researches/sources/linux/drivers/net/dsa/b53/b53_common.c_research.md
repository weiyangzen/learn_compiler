# Research: sources/linux/drivers/net/dsa/b53/b53_common.c

## Purpose
This file is the common DSA switch implementation for Broadcom B53-family switches. It contains chip tables, setup/reset logic, DSA switch operations, VLAN and bridge programming, ARL/FDB/MDB handling, ethtool statistics, phylink MAC operations, mirroring, EEE, MTU, ageing time, and the exported allocation/detection/registration API used by all B53 bus backends.

## Important APIs/data structures
The central object is `struct b53_device` from `b53_priv.h`, populated by `b53_switch_alloc`, detected by `b53_switch_detect`, initialized by `b53_switch_init`, and registered by `b53_switch_register`. `struct b53_chip_data` maps chip IDs to VLAN count, enabled port mask, IMP/CPU port, VLAN table register offsets, ARL dimensions, jumbo registers, duplex register, and ARL operation variant. `struct b53_mib_desc` tables describe per-chip MIB counters. `struct b53_arl_ops` abstracts ARL entry formats across BCM5325/5365, BCM5389/5397/5398/63xx, and newer formats.

## Control flow
Backends allocate a `b53_device` with bus-specific `b53_io_ops`, then call `b53_switch_register`. Registration uses platform data or hardware detection, initializes chip-specific metadata and runtime arrays, then registers DSA. DSA `.setup` resets hardware, seeds default VLAN membership, resets MIB counters, applies VLAN/forwarding configuration, enables CPU ports, disables user ports, and registers devlink VLAN resources. Port enable/disable controls PHY power/IRQ hooks and port control registers. VLAN operations update in-memory `dev->vlans`/`dev->ports` and hardware tables when filtering is active. FDB/MDB operations lock `arl_mutex`, perform ARL read/modify/write, and handle multicast entries as port masks. Phylink callbacks program RGMII/MII delays, forced link state, SerDes handoff, and EEE.

## Dependencies
The file depends on DSA, phylink, PHY/MDIO helpers, switchdev bridge/VLAN/MDB/FDB objects, ethtool, devlink resources, GPIO reset support, and B53 register/priv headers. All hardware I/O is routed through the bus-provided `b53_io_ops`.

## Integration points
It exports common functions for backend drivers and for related Broadcom switch users: switch allocation/register/remove wrappers, port setup/enable/disable, Broadcom tag setup, VLAN/bridge/FDB/MDB/mirror operations, ethtool stats, devlink resources, EEE, and ageing time. `b53_switch_ops` is the DSA integration surface, while `b53_phylink_mac_ops` integrates with phylink.

## Risks
Many code paths are chip-variant-sensitive; incorrect chip ID, enabled port mask, ARL format, or VLAN table register selection can corrupt switch state. VLAN filtering is global and re-applies switch configuration, so multi-bridge scenarios rely on DSA enforcing global semantics. ARL operations have bounded polling and can return `-ENOSPC` or timeout. Broadcom tag selection has CPU-port restrictions and stacked-switch limitations. Resume/setup paths restore in-memory VLAN/EEE state, so missing state updates can lead to hardware/software divergence.

## Test/build signals
Useful build signals are successful linkage for all B53 backends against exported symbols. Runtime signals include detected switch name/revision, DSA registration, default VLAN connectivity through the CPU port, bridge join/leave isolation, FDB/MDB add/delete/dump, ethtool MIB reads, phylink link up/down across fixed/PHY/SerDes modes, devlink VLAN resource occupancy, and correct operation on older 5325/5365 and newer 53xx/58xx/63xx variants.
