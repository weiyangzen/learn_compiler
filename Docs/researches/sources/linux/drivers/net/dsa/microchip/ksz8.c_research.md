# Research: sources/linux/drivers/net/dsa/microchip/ksz8.c

## Purpose
This file implements KSZ8-family switch operations for the Microchip KSZ common DSA driver. It covers reset, MTU programming, queue split, MIB counters, static/dynamic MAC tables, VLAN tables, PHY register emulation, port membership, mirroring, CPU-port setup, phylink link-up handling, errata, STP address setup, and switch init/exit helpers.

## Important APIs/Data Structures
- Public functions declared in `ksz8.h` include `ksz8_setup()`, `ksz8_reset_switch()`, PHY read/write helpers, MIB helpers, FDB/MDB helpers, VLAN helpers, mirror helpers, `ksz8_config_cpu_port()`, and `ksz8_switch_init()`.
- Indirect helpers `ksz8_ind_read8()`, `ksz8_ind_write8()`, `ksz8_r_table()`, and `ksz8_w_table()` serialize access to EEE/ACL/PME, MIB, VLAN, and MAC tables under `dev->alu_mutex`.
- `struct alu_struct` from the common layer represents static MAC table entries.
- `dev->info` supplies family-specific register, mask, shift, counter, VLAN, and static-table limits.
- `dev->vlan_cache` mirrors hardware VLAN entries for DSA VLAN operations.

## Control Flow
Setup enables ingress MTU enforcement, software untagging of bridge PVIDs, global VLAN filtering, link-change fast aging, aggressive backoff, VLAN boundary behavior, tag insertion on supported chips, VLAN cache preload, PME disablement, and errata handling. Port setup enables storm control, queue split, priority behavior, port membership, and WoL defaults. DSA common callbacks call into this file for FDB/MDB updates, VLAN add/delete/filtering, mirror configuration, PHY emulation, MIB reads, MTU changes, and phylink link-up programming.

## Dependencies
The file depends on `ksz_common.h` for device state and low-level register helpers, `ksz8_reg.h` for register definitions, DSA and switchdev types, phylink, phylib MII constants, Micrel PHY definitions, VLAN/bridge helpers, and Ethernet helpers.

## Integration Points
`ksz_common` chip tables select these functions through `dev_ops` for KSZ8463, KSZ8863/8873, KSZ8895/8864, and KSZ879x families. Bus wrappers provide regmaps; the common DSA layer invokes these family operations. The SMI wrapper uses this implementation for KSZ8863/KSZ8873 through `ksz_switch_register()`.

## Risks
The file supports several related but different register layouts, so many paths branch on chip family. VLAN filtering is unsupported on KSZ88x3 and KSZ8463. Static MAC table space is limited. MIB and table access must hold the ALU mutex. PHY register emulation maps MIIM registers to switch-specific SMI registers and has family-specific reverse logic. Some source lines are duplicated in the provided file, which is a build/review risk. Flow control cannot express all asymmetric cases on these chips.

## Test/Build Signals
Build through `NET_DSA_MICROCHIP_KSZ_COMMON`. Runtime signals include successful reset/init, CPU port selection, tail tag enablement, port membership isolation, PHY register read/write behavior, FDB/MDB add/delete/dump, VLAN add/delete on supported families, MIB counter stability, mirror add/delete, MTU changes on CPU port, and errata register writes on affected KSZ87xx devices.
