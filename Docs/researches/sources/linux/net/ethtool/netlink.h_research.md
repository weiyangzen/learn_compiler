# Research: sources/linux/net/ethtool/netlink.h

## Purpose
`netlink.h` declares shared ethtool netlink helpers and provides inline update/encoding utilities used by individual ethtool netlink command implementations. It is the local interface between the generic dispatcher in `netlink.c` and per-command handlers.

## Important APIs/Data Structures
- Declarations cover broadcast sequence management, header parsing, reply header filling, reply/dump/broadcast/unicast message creation, multicast, and notifications.
- `ethnl_strz_size()` and `ethnl_put_strz()` size and emit fixed-length `ETH_GSTRING_LEN` strings as nul-terminated netlink strings.
- Update helpers include `ethnl_update_u32()`, `ethnl_update_u8()`, `ethnl_update_bool32()`, `ethnl_update_bool()`, `ethnl_update_binary()`, and `ethnl_update_bitfield32()`.
- The header references `struct ethnl_req_info`, `struct net_device`, `struct genl_info`, `struct sk_buff`, and `struct netlink_callback`.

## Control Flow
Most functions are declarations implemented in `netlink.c`. The inline update helpers follow a common pattern: if the attribute is absent, do nothing; otherwise decode the value, compare with the destination, update only on change, and set a caller-provided modification flag. `ethnl_update_binary()` copies up to the smaller of destination length and attribute payload length. `ethnl_update_bitfield32()` applies a selector mask to merge requested bit changes.

## Dependencies
The header depends on UAPI ethtool netlink definitions, netdevice types, generic netlink, and net sockets. Its inline helpers depend on netlink attribute accessors and `ETH_GSTRING_LEN`.

## Integration Points
Every per-command netlink file in this subset includes `netlink.h` for policies, setters, reply helpers, and notification entry points. SET handlers use update helpers to detect no-op requests and return zero without notifying. Notification helpers and firmware-flash socket tracking use the declarations implemented by `netlink.c`.

## Risks
The update helpers assume the attribute policy already enforced type and size. `ethnl_update_binary()` compares and copies only the truncated length if the payload is shorter than the destination, which is appropriate for current callers only if partial binary updates are intentional. All helpers update modification flags but never clear them, so callers must initialize `mod` to false.

## Test/Build Signals
Build signals include successful inclusion by all ethtool netlink handlers and no duplicate helper definitions. Behavioral tests should cover absent attributes, no-op attributes, value changes, boolean normalization from u8, bitfield selector updates, and fixed string emission for non-nul-terminated `ETH_GSTRING_LEN` buffers.
