# Research: sources/linux/net/ethtool/bitset.h

## Purpose
This header declares the ethtool netlink bitset helper interface used by request handlers. It abstracts compact versus verbose netlink bitset representation and `u32[]` versus `unsigned long[]` kernel bitmap storage.

## Important APIs and Data Structures
The key constant is `ETHNL_MAX_BITSET_SIZE`, capped at `S16_MAX` for netlink policy validation. Declared APIs are `ethnl_bitset_is_compact()`, size and put helpers for `u32` and `unsigned long` bitmaps, `ethnl_update_bitset()`/`ethnl_update_bitset32()`, and `ethnl_parse_bitset()`. The prototypes use `struct sk_buff`, `struct nlattr`, `struct netlink_ext_ack`, and `ethnl_string_array_t`.

## Control Flow
Handlers include this header, estimate reply size with a size helper, emit nested attributes with a put helper, and apply set requests with update or parse helpers. The header itself does not implement flow but defines the contract used by `bitset.c` and its callers.

## Dependencies
The header includes only its guard and relies on types made available through ethtool netlink/common includes in callers. It depends conceptually on `netlink.h` for `ethnl_string_array_t` and on netlink/skbuff declarations.

## Integration Points
The header is shared by handlers such as `debug.c`, `eee.c`, `features.c`, and `fec.c`. It is the local API boundary that keeps ethtool netlink bitset ABI details out of individual feature handlers.

## Risks
Prototype changes have a wide blast radius across ethtool netlink. Changing `ETHNL_MAX_BITSET_SIZE` affects accepted user-space messages. Callers must pass the correct bitmap representation to the matching helper family.

## Test and Build Signals
Build signals are compiler errors in ethtool netlink users if signatures drift. Runtime validation is indirect through all handlers that encode or parse named bitsets.
