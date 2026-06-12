# Research: sources/linux/net/ethtool/eee.c

## Purpose
This file implements ethtool netlink get/set support for Energy Efficient Ethernet settings and advertised EEE link modes.

## Important APIs and Data Structures
Local structures are `eee_req_info` and `eee_reply_data`, carrying `struct ethtool_keee`. Public objects are `ethnl_eee_get_policy`, `ethnl_eee_set_policy`, and `ethnl_eee_request_ops`. It uses `link_mode_names` and bitset helpers for supported, advertised, and peer-advertised EEE modes.

## Control Flow
GET checks for `get_eee`, calls the driver, sizes two bitsets plus scalar fields, and emits our advertised modes masked by supported modes, peer modes, active/enabled flags, TX LPI enable, and TX LPI timer. SET validates get/set availability, reads current EEE state, updates advertised modes with `ethnl_update_bitset()`, updates boolean and timer attributes, returns on no-op, and calls `set_eee()`.

## Dependencies
The file depends on common ethtool netlink request handling, driver `get_eee`/`set_eee` callbacks, named link mode tables, and bitset parsing/encoding.

## Integration Points
It maps the kernel's `struct ethtool_keee` into the generic netlink ABI. Link mode names from `common.c` ensure EEE advertised modes use the same naming as link mode handlers.

## Risks
Advertised modes must remain constrained by supported modes in replies. SET relies on driver validation for combinations that are syntactically valid but hardware-invalid. Boolean netlink attributes are accepted as `NLA_U8`, so update helpers must coerce them consistently.

## Test and Build Signals
Runtime signals include `EEE_GET` reflecting driver EEE state, compact/verbose mode bitsets working, no-op SET returning without driver changes, and driver errors surfacing from `set_eee()`.
