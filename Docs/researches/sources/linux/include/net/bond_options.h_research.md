# Research: sources/linux/include/net/bond_options.h

## Purpose

This header defines the bonding option registry interface. It assigns option IDs, declares option/value metadata, and provides helper functions for parsing and applying bonding configuration from netlink, sysfs-style strings, and internal callers.

## Important APIs/data structures

- `BOND_OPT_MAX_NAMELEN`, `BOND_OPT_VALID()`, and `BOND_MODE_ALL_EX()` are general option helpers.
- Option flags `BOND_OPTFLAG_NOSLAVES`, `BOND_OPTFLAG_IFDOWN`, and `BOND_OPTFLAG_RAWVAL` describe preconditions and parsing behavior.
- Value flags `BOND_VALFLAG_DEFAULT`, `BOND_VALFLAG_MIN`, and `BOND_VALFLAG_MAX` annotate legal/default values.
- The `BOND_OPT_*` enum assigns stable IDs for mode, hash policy, ARP/NS targets, delays, LACP settings, primary selection, peer notifications, ALB/TLB settings, actor settings, priorities, coupled control, and broadcast neighbor options.
- `struct bond_opt_value` carries either a string, numeric value, raw extra bytes, or slave device pointer when applying/parsing an option.
- `struct bond_option` describes each option: id, name, description, flags, unsupported modes, accepted values, and setter callback.
- `__bond_opt_init()` and macros such as `bond_opt_initval()`, `bond_opt_initstr()`, `bond_opt_initextra()`, and `bond_opt_slave_initval()` initialize option arguments consistently.

## Control flow

Callers construct a `bond_opt_value`, then use `__bond_opt_set()` or `__bond_opt_set_notify()` to validate and apply an option. Parsing is delegated to `bond_opt_parse()`, option metadata lookup to `bond_opt_get()` or `bond_opt_get_by_name()`, and value lookup to `bond_opt_get_val()`. The helper `bond_opt_tryset_rtnl()` applies string input while acquiring the required RTNL context. Option-specific setter callbacks receive the resolved `struct bonding *` and parsed value.

## Dependencies

The header includes bit, limit, type, and string helpers. It forward-declares `struct netlink_ext_ack`, `struct nlattr`, and `struct bonding`; it also references `struct net_device` and `struct slave` through value storage and IPv6 conditional declarations. IPv6 neighbor-solicitation target helpers are gated by `CONFIG_IPV6`.

## Integration points

Bonding netlink and sysfs configuration paths use the option IDs and setters. `bonding.h` includes this header because `struct bonding` contains `struct bond_params`, and multiple mode-specific headers rely on options such as LACP rate, ALB learning interval, and actor settings. ARP and NS target cleanup helpers connect option changes to per-bond target state and multicast address maintenance.

## Risks

Option IDs are bit-position-sensitive according to the enum comment, so reordering can break masks or table indexing. `__bond_opt_init()` only copies `extra` data when `extra_len <= BOND_OPT_EXTRA_MAXLEN`; callers must handle oversized raw data. Exactly one of numeric value or string should be active, with `ULLONG_MAX` used as the sentinel. Setter callbacks must enforce mode restrictions, no-slave/down-only constraints, and netlink error reporting consistently.

## Test/build signals

Builds should cover IPv4-only and IPv6-enabled configurations. Unit or integration tests should validate option lookup by ID/name, min/max/default parsing, raw-value parsing, unsupported-mode rejection, RTNL setter paths, netlink extended acknowledgements, ARP/NS target clearing, and notification behavior from `__bond_opt_set_notify()`.
