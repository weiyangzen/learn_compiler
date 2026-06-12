# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.c

## Purpose

This file programs and maintains the Marvell PPv2 header parser TCAM/SRAM tables. It builds the default parser pipeline for Marvell header, MAC DA, DSA/EDSA tags, VLAN/VID filtering, L2 ethertypes, PPPoE, IPv4, IPv6, and flow ID generation. It also exposes runtime mutators for MAC address acceptance, promiscuous mode, DSA tag mode, VLAN filters, per-port default flows, custom flow entries, and parser hit counters.

## Important APIs and Data Structures

- `mvpp2_prs_default_init()` allocates parser shadow state, clears hardware tables, invalidates all entries, initializes per-port parser lookup state, and installs all default parser entries.
- `mvpp2_prs_init_from_hw()` reads one hardware parser entry into `struct mvpp2_prs_entry` under `prs_spinlock`.
- `mvpp2_prs_mac_da_accept()`, `mvpp2_prs_update_mac_da()`, `mvpp2_prs_mac_del_all()`, and `mvpp2_prs_mac_promisc_set()` manage MAC DA accept/drop behavior.
- `mvpp2_prs_vid_entry_add()`, `mvpp2_prs_vid_entry_remove()`, `mvpp2_prs_vid_remove_all()`, `mvpp2_prs_vid_enable_filtering()`, and `mvpp2_prs_vid_disable_filtering()` manage per-port VID filtering entries.
- `mvpp2_prs_tag_mode_set()` switches per-port DSA/EDSA parser entries.
- `mvpp2_prs_add_flow()` and `mvpp2_prs_def_flow()` create flow lookup entries that place flow IDs in SRAM AI bits.
- `mvpp2_prs_hits()` reads the TCAM hit counter for a parser entry.
- The implementation relies on `struct mvpp2_prs_entry` from the header: one entry index plus TCAM and SRAM word arrays.
- `priv->prs_shadow` mirrors TCAM validity, lookup ID, UDF type, finish state, and result-info fields so software can search and update hardware entries.
- `priv->prs_double_vlans` tracks allocated AI numbers for double-VLAN parser chains.

## Control Flow

Initialization clears all TCAM/SRAM entries, invalidates every TCAM row, configures each port to start at `MVPP2_PRS_LU_MH`, and installs default entries in this order: default flow, Marvell header, MAC, DSA, VID, L2 ethertype, VLAN, PPPoE, IPv6, then IPv4. The order matters because helpers allocate from shared free TCAM ranges and because double-VLAN entries are placed before single/triple-VLAN entries.

Parser entry construction follows a repeated pattern: zero a local `struct mvpp2_prs_entry`, set lookup and port match masks in TCAM, write byte patterns such as MAC addresses or ethertypes, program SRAM result-info bits, shift/UDF offsets, AI bits, and next lookup ID, update the shadow entry, then write the entry to hardware with `mvpp2_prs_hw_write()`. Hardware access is indirect through parser index registers.

Runtime paths take `priv->prs_spinlock`, search the shadow table for matching entries, read hardware state into a local entry, modify masks or SRAM fields, then write back. Removing a MAC or VID can invalidate a TCAM row and clear the shadow-valid bit.

## Dependencies

This file depends on Linux networking headers for Ethernet, IPv4, IPv6, and PPP protocol constants, plus `mvpp2.h` for MMIO helpers, register definitions, port/device structures, tag-mode constants, and parser result/cast enums. It depends on `mvpp2_prs.h` for table sizes, reserved entry IDs, lookup IDs, SRAM/TCAM bit layouts, and exported prototypes.

## Integration Points

The main MVPP2 driver calls `mvpp2_prs_default_init()` during device initialization. Port setup and netdevice operations call MAC, VLAN, promiscuous, tag-mode, and flow helpers as user configuration changes. Debug or diagnostics can call `mvpp2_prs_hits()` and `mvpp2_prs_init_from_hw()` to inspect parser state.

## Risks

TCAM entry ranges are tightly partitioned between fixed defaults, MAC filters, VID filters, and free dynamic entries; off-by-one errors or wrong allocation direction can make rules shadow one another. All parser hardware reads and writes assume `prs_spinlock` protection; missing locking would corrupt indirect access. VLAN AI allocation is limited and only tracks double-VLAN combinations in software. Several init helpers return errors after partially programming earlier entries, so callers must treat parser initialization failure as a device bring-up failure. The IPv6 init code sets some shadow lookup IDs to `MVPP2_PRS_LU_IP4` for IPv6 entries, which is worth preserving or auditing carefully before refactoring because software searches may depend on shadow metadata.

## Test and Build Signals

Build coverage comes from compiling the MVPP2 driver with this source and `mvpp2_prs.h`. Runtime signals include successful device probe, correct link traffic classification, working unicast/multicast/promiscuous mode changes, VLAN filtering behavior, DSA/EDSA tagged traffic, and sane TCAM hit counters. Negative signals include `-EINVAL`, `-ERANGE`, or `-ENOENT` from parser allocation/search helpers during initialization or netdevice configuration.
