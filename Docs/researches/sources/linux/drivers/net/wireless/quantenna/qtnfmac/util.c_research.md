# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/util.c

## Purpose
`util.c` implements qtnfmac utility routines for managing a virtual-interface station list and converting Quantenna chip IDs to readable strings.

## Important APIs/data structures
- `qtnf_sta_list_init()` initializes the list head and atomic size.
- `qtnf_sta_list_lookup()` finds a station node by MAC address.
- `qtnf_sta_list_lookup_index()` returns a station node by zero-based list index.
- `qtnf_sta_list_add()` allocates and appends a station node if it does not already exist, then bumps `vif->generation`.
- `qtnf_sta_list_del()` removes a station by MAC address, frees it, and bumps `vif->generation`.
- `qtnf_sta_list_free()` deletes all nodes and resets list state.
- `qtnf_chipid_to_string()` maps chip IDs from `qtn_hw_ids.h` to human-readable names and is exported GPL-only.

## Control flow
Station-list operations are linear list traversals over `list->head`. Add checks for an existing node first, allocates with `kzalloc_obj()`, copies the MAC address, appends, increments size, and increments the VIF generation. Delete looks up the node, unlinks and frees it, decrements size, increments generation, and returns whether anything was removed. Free iterates with the safe list macro, deletes every node, and reinitializes the head.

## Dependencies
The file includes `util.h` and `qtn_hw_ids.h`. It depends on `struct qtnf_sta_list`, `struct qtnf_sta_node`, and `struct qtnf_vif` from `core.h`, kernel list APIs, atomics, memory allocation, `ether_addr_equal()`, `ether_addr_copy()`, and the chip ID constants.

## Integration points
- qtnfmac AP/station event handling uses the station list to track associated peers visible to cfg80211.
- Generation increments can signal station-list changes to readers using indexed iteration.
- Chip ID string conversion is used by hardware/bus logging and is exported for other qtnfmac modules.

## Risks
- The list operations do not take a lock; callers must provide synchronization around concurrent add/delete/lookup/free.
- Indexed lookup is O(n) and should not be used in hot paths with large station lists.
- Add returns an existing node without changing generation, which is correct for idempotence but important for callers expecting a new association event.
- Free assumes the list was initialized and not concurrently traversed.

## Test/build signals
- Build validates the core struct field names and exported symbol.
- Unit-style tests should cover null MAC lookup/add, duplicate add, delete missing/present, index bounds, and free after multiple entries.
- Runtime AP tests should confirm station association/deauthentication events update list size and VIF generation consistently.
