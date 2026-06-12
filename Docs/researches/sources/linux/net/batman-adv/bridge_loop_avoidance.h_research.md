# Research: sources/linux/net/batman-adv/bridge_loop_avoidance.h

## Purpose
Defines the public BLA interface and no-op fallbacks when bridge loop avoidance is not built. It lets forwarding, DAT, netlink, and hard-interface code call BLA logic without scattering preprocessor conditionals.

## Important APIs/data structures
The always-available inline `batadv_bla_is_loopdetect_mac()` recognizes the `BA:BE` loopdetect source prefix. With `CONFIG_BATMAN_ADV_BLA`, the header declares TX/RX filters, backbone/claim checks, duplicate checks, status/lifecycle functions, and netlink dump functions. With DAT enabled it also declares `batadv_bla_check_claim()`. Without BLA, inline stubs generally return "not handled" or `-EOPNOTSUPP`, while `batadv_bla_check_claim()` returns true.

## Control flow
The header-level control is compile-time selection. Callers can always invoke these functions; the actual behavior is either full BLA processing in `bridge_loop_avoidance.c` or minimal stubs that allow normal forwarding to continue.

## Dependencies
Depends on core batman-adv types from `main.h`, Linux netdevice/netlink/skb types, and compile-time symbols `CONFIG_BATMAN_ADV_BLA` and `CONFIG_BATMAN_ADV_DAT`.

## Integration points
Used by mesh-interface TX/RX paths, broadcast duplicate checks, DAT ARP reply filtering, netlink command handlers, and hard-interface primary-address updates. `BATADV_BLA_CRC_INIT` is exposed for BLA CRC initialization in enabled builds.

## Risks
The fallback return values define behavior when BLA is disabled; changing them can alter forwarding semantics across the module. The header currently presents two versions of `batadv_bla_check_claim()` depending on feature combinations, so signature consistency matters for DAT callers.

## Test/build signals
Build matrix should include BLA enabled/disabled and DAT enabled/disabled. Tests should confirm disabled builds compile and preserve forwarding, while enabled builds link to all declarations and expose netlink dump operations.
