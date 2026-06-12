# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_mac.h

## Purpose
This header contains shared MAC definitions used by FMan MAC implementations. It defines Ethernet address conversion helpers, pause/PFC constants, MAC exception identifiers, MAC initialization parameters, and small hash-table helpers for multicast and unicast address filtering.

## Important APIs/Data Structures
Important types are `enet_addr_t`, `enum fman_mac_exceptions`, `struct fman_mac_params`, `struct eth_hash_entry`, and `struct eth_hash_t`. Inline helper APIs include `alloc_hash_table()`, `free_hash_table()`, and `dequeue_addr_from_hash_entry()`. `ENET_ADDR_TO_UINT64()` and `MAKE_ENET_ADDR_FROM_UINT64()` convert MAC addresses between byte-array and integer forms.

## Control Flow
The inline control flow is limited to hash-table allocation and cleanup. `alloc_hash_table()` allocates a table object, allocates a list-head array, and initializes every bucket. `free_hash_table()` walks each bucket, removes each `eth_hash_entry`, frees entries, frees the bucket array, and then frees the table.

## Dependencies
The header includes `fman.h` plus Linux slab, PHY, and Ethernet definitions. Hash helpers depend on kernel list APIs and allocation wrappers such as `kmalloc_obj()` and `kmalloc_objs()`, which are expected to be available through the broader kernel/source environment.

## Integration Points
`fman_dtsec.c` and `fman_memac.c` use this header for shared exception enums, callback signatures, initialization parameters, address conversion, and hash-table lifecycle. Higher-level MAC-device probing passes `struct fman_mac_params` to concrete initialization functions so callbacks and FMan handles are wired consistently.

## Risks
The exception enum combines 1G dTSEC, 10G, mEMAC, timestamp, and magic-packet events in one namespace; mapping functions in individual MAC drivers must keep their switch statements aligned. The hash helpers are inline and shared, so allocation or list-lifecycle bugs affect both dTSEC and mEMAC. Address conversion macros assume canonical six-byte Ethernet order.

## Test/Build Signals
Build signals include successful compilation of both dTSEC and mEMAC users after enum or helper changes. Runtime signals include stable multicast/unicast filter add/remove behavior, no leaks on MAC teardown, and correct exception callback IDs from each MAC implementation.
