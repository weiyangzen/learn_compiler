# Research: sources/linux/include/linux/netfilter_arp/arp_tables.h

## Purpose
Declares the in-kernel ARP tables interface layered on x_tables for filtering ARP packets.

## Important APIs/Data Structures
`arpt_standard` and `arpt_error` pair ARP entries with standard/error x_tables targets. `ARPT_ENTRY_INIT`, `ARPT_STANDARD_INIT`, and `ARPT_ERROR_INIT` initialize built-in entries. APIs include `arpt_alloc_initial_table()`, `arpt_register_table()`, `arpt_unregister_table()`, and `arpt_do_table()`. Compat builds define `compat_arpt_entry` and `compat_arpt_get_target()`.

## Control Flow
An ARP table registers with netfilter hooks, receives skbs in `arpt_do_table()`, evaluates ARP-specific entry matches, and dispatches x_tables targets for verdicts.

## Dependencies
Depends on interface, IPv4/ARP, skb, UAPI ARP table structures, and x_tables target types through included UAPI/kernel headers.

## Integration Points
Connects ARP netfilter hooks to the shared x_tables table machinery and supports 32-bit compat rule layout.

## Risks
ARP field values are documented as network byte order while flags are host byte order. Target offsets and next offsets must be validated to prevent malformed rule traversal.

## Test/Build Signals
Builds with ARP tables support and optional compat. Tests should load simple ACCEPT/DROP/error rules, exercise initial table allocation, verify ARP field masks, and test compat userspace rule insertion.
