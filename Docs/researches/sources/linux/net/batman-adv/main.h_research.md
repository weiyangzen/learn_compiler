# Research: sources/linux/net/batman-adv/main.h

## Purpose
`main.h` is the common definition and helper header for the batman-adv core. It defines driver metadata, protocol constants, timing values, queue sizes, mesh states, uevent enums, shared globals, exported core function prototypes, and inline helpers used throughout the subsystem.

## Important APIs and Data Structures
- Driver/version constants include `BATADV_SOURCE_VERSION`, `BATADV_COMPAT_VERSION` via UAPI, and driver name/description strings.
- Protocol parameters define TQ bounds, TTL, purge and TT timeouts, B.A.T.M.A.N. V probing values, fragmentation limits, BLA intervals, duplicate-list limits, and queue lengths.
- `enum batadv_mesh_state` encodes inactive, active, and deactivating mesh states.
- `enum batadv_uev_action` and `enum batadv_uev_type` define the uevent action/type vocabulary used by `batadv_throw_uevent()`.
- Shared globals declared here include `batadv_hardif_list`, `batadv_hardif_generation`, and `batadv_event_workqueue`.
- Inline helpers include `batadv_print_vid()`, `batadv_compare_eth()`, `batadv_has_timed_out()`, sequence-number comparison macros, per-CPU counter updates, and `BATADV_SKB_CB()`.
- Function declarations expose mesh lifecycle, receive path, receive-handler registration, VLAN extraction, AP isolation lookup, and uevent throwing.

## Control Flow
- This header has no runtime control flow of its own, but it shapes control flow by providing common predicates and state values.
- `batadv_has_timed_out()` standardizes timeout comparisons using jiffies plus millisecond conversion.
- `batadv_seq_before()` and `batadv_seq_after()` implement wrap-aware predecessor/successor tests for same-typed sequence numbers.
- Counter helpers write to per-CPU storage from fast paths without summing global state.
- `BATADV_MAX_MTU` depends on `batadv_max_header_len()`, tying mesh-interface MTU bounds to packet header definitions.

## Dependencies
- Includes Linux kernel networking, VLAN, jiffies, atomic, percpu, skb, and type headers.
- Includes UAPI batman-adv packet definitions and local `types.h`.
- Relies on `struct batadv_priv`, `struct batadv_hard_iface`, `struct batadv_meshif_vlan`, and `struct batadv_skb_cb` definitions from local types.

## Integration Points
- Almost every listed source file includes `main.h`, making these constants and helpers part of the core cross-file contract.
- Mesh lifecycle declarations are implemented in `main.c` and called from the mesh-interface netdev destructor/init path.
- Receive function declarations connect hard-interface packet type registration with the core receive dispatcher.
- VLAN and AP-isolation helpers are used by mesh transmit/receive and netlink configuration paths.

## Risks
- The sequence macros intentionally use type tricks to force compatible operands; misuse with surprising integer widths can still lead to ambiguous half-window comparisons.
- Constants are global protocol behavior; changing timeout, queue, or size values can affect routing convergence, memory pressure, and wire compatibility.
- `BATADV_MAX_MTU` is function-dependent, so code using it during early netdev setup must tolerate the function call in macro form.
- `batadv_add_counter()` assumes `bat_priv->bat_counters` is allocated; callers must be within a mesh-interface lifetime where per-CPU counters exist.

## Test and Build Signals
- Build coverage catches many type and declaration regressions because this header is included broadly.
- Good validation targets include sequence-number wrap tests, timeout comparisons around jiffies rollover, counter availability during mesh lifecycle, and compile tests across feature configurations such as multicast, DAT, BLA, debug, and B.A.T.M.A.N. V.
