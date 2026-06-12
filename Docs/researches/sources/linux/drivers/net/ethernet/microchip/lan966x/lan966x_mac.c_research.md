# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_mac.c

## Purpose
This file manages the LAN966x hardware MAC table and synchronizes learned/locked entries with switchdev bridge FDB notifications.

## Important APIs/Data Structures
It defines MACACCESS command constants, `struct lan966x_mac_entry` for the software shadow list, and `struct lan966x_mac_raw_entry` for hardware row scanning. Exported APIs learn/forget normal, locked, CPU, and IP multicast MAC entries; initialize/purge the table; set ageing; add/delete switchdev FDB entries; migrate LAG entries; and handle MAC table interrupts.

## Control Flow
Learn and forget paths select MAC/VLAN into hardware data registers, issue MACACCESS commands, and poll for idle under `mac_lock`. User-added FDB entries are shadowed in `lan966x->mac_entries`, learned as locked entries, and reported offloaded. The MAC IRQ scans changed rows using `SYNC_GET_NEXT`, compares raw hardware rows with the software list, emits delete notifications for aged entries, and emits add notifications for newly learned hardware entries.

## Dependencies
It depends on switchdev notifier APIs, LAN966x register access, MAC entry type definitions from `lan966x_main.h`, LAG state through `port->bond`, and the ANA MACACCESS hardware table.

## Integration Points
FDB and MDB code call learn/forget helpers. LAG code calls replacement/removal helpers during first-port changes. The ANA IRQ handler in `lan966x_main.c` delegates to `lan966x_mac_irq_handler`. Bridge FDB state is updated via switchdev notifications.

## Risks
Hardware MAC table commands are serialized with a spinlock and polling; timeout handling affects all FDB operations. The software shadow list must stay consistent with hardware row scans and LAG migrations. Learned entries with invalid destination indexes are warned and skipped.

## Test/Build Signals
Runtime validation includes bridge learning/offload notifications, ageing-driven delete notifications, static FDB add/delete, LAG member migration, MDB programming through IP/L2 entry types, and no MACACCESS timeout logs.
