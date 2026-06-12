# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_mdb.c

## Purpose
This file implements multicast database offload for LAN966x bridge ports. It tracks MDB entries, allocates shared PGID resources for L2 multicast, and programs MAC table entries for IPv4, IPv6, and generic L2 multicast groups.

## Important APIs/Data Structures
`struct lan966x_mdb_entry` stores MAC, VLAN, port mask, CPU-copy count, and optional PGID. `struct lan966x_pgid_entry` stores a reusable hardware PGID index, port mask, and refcount. Exported APIs initialize/deinitialize MDB state, handle port MDB add/delete, write/erase CPU-copy entries for a VLAN, clear all hardware MDB entries, and restore them.

## Control Flow
MDB add classifies the multicast MAC as IPv4, IPv6, or locked L2. IPv4/IPv6 entries encode the front-port mask into the MAC bytes and program `lan966x_mac_ip_learn` without allocating PGIDs. L2 entries allocate or share a PGID matching the target port mask, write `ANA_PGID`, and learn a locked MAC to that PGID. Deletes remove old hardware state, update CPU/front-port references, free empty entries, and reprogram modified groups. VLAN CPU membership changes call write/erase helpers to add or remove CPU copy behavior.

## Dependencies
It depends on switchdev MDB objects, MAC learn/forget helpers, VLAN CPU membership checks, ANA PGID registers, PGID constants, and list/refcount APIs from `lan966x_main.h`.

## Integration Points
Switchdev object handlers call `lan966x_handle_port_mdb_add` and `lan966x_handle_port_mdb_del`. VLAN code calls write/erase helpers when CPU VLAN membership changes. MAC table code performs the final hardware learn/forget operations.

## Risks
PGID entries are limited to the general-purpose PGID range and can return `-ENOSPC`. CPU-copy accounting must remain balanced for bridge master references. The IP multicast MAC encoding intentionally overloads MAC bytes with port masks, so misuse outside IP multicast entry types would corrupt addresses.

## Test/Build Signals
Runtime validation includes bridge MDB add/delete, IPv4/IPv6 multicast group forwarding, L2 multicast PGID reuse, VLAN CPU membership toggles updating CPU copy, and clean deinit freeing all MDB/PGID list entries.
