# Research: sources/linux/net/ethtool/privflags.c

## Purpose
`privflags.c` implements ethtool netlink private flags GET/SET. It exposes driver-defined private flag names and values as a named bitset and lets userspace update those flags.

## Important APIs/Data Structures
- `struct privflags_reply_data` stores allocated private flag names, flag count, and current u32 flag value.
- `ethnl_get_priv_flags_info()` fetches string-set count and names, truncating usable flags to 32 because `get_priv_flags()` returns u32.
- `ethnl_bitset32_size()`, `ethnl_put_bitset32()`, and `ethnl_update_bitset32()` provide named bitset encoding and updates.
- GET and SET policies accept a common header and nested `ETHTOOL_A_PRIVFLAGS_FLAGS`.
- `ethnl_privflags_request_ops` registers callbacks and cleanup.

## Control Flow
GET validates that the driver supplies `get_priv_flags`, `get_sset_count`, and `get_strings`, begins ethtool ops, allocates names, reads current flags, and fills a named bitset reply. Cleanup frees the names array. SET requires the flags attribute and get/set/count/string callbacks. It detects compact bitset form; non-compact updates allocate names for name-based parsing, while compact updates can skip names. It reads current flags, applies requested bit changes, returns no-op when unchanged, or calls `set_priv_flags()`.

## Dependencies
The file depends on `bitset.h`, `common.h`, `netlink.h`, and driver ethtool private-flag callbacks. It uses `ETH_GSTRING_LEN` names from the `ETH_SS_PRIV_FLAGS` string set.

## Integration Points
`netlink.c` registers GET/SET/NTF for private flags. Legacy ioctl private flags in `ioctl.c` call the same driver get/set callbacks and emit private flag notifications.

## Risks
Drivers can report more than 32 private flags through string sets, but only the low 32 can be represented by `get_priv_flags()`. The code warns once and truncates, while still allocating enough space for all reported names before truncation. Named bitset updates depend on stable driver string names.

## Test/Build Signals
Tests should cover compact and non-compact bitsets, missing required flags attribute, unsupported driver callbacks, more than 32 reported names, no-op updates, invalid flag names, successful set and notification, and cleanup after allocation.
