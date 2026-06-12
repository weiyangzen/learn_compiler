# Research: sources/linux/net/netlabel/netlabel_addrlist.h

## Purpose
`netlabel_addrlist.h` declares NetLabel address-list structures, iteration macros, search/add/remove APIs, and audit helper interfaces for IPv4 and optional IPv6 lists.

## Important APIs/data structures
Important structures are `struct netlbl_af4list` and `struct netlbl_af6list`, each carrying address, mask, valid flag, and list node. The header defines internal entry conversion helpers, valid-entry iteration helpers, `netlbl_af4list_foreach*` macros, optional IPv6 equivalents, function prototypes, and audit stubs when `CONFIG_AUDIT` is disabled.

## Control flow
The inline helpers and macros advance through lists while skipping entries whose `valid` flag is clear. RCU variants use `rcu_dereference(list_next_rcu())`. There is no standalone runtime flow beyond expansion at call sites.

## Dependencies
Dependencies include Linux types, RCU, list APIs, IPv6 address types, audit buffer declarations, and configuration symbols `CONFIG_IPV6` and `CONFIG_AUDIT`.

## Integration points
This header is included by NetLabel implementation files that maintain address mappings. It defines the caller-facing contract for locking, RCU iteration, and optional audit output.

## Risks
The iteration macros assume the list head and valid flags are maintained correctly by callers. RCU and non-RCU variants must be used in the right locking context. Optional IPv6/audit sections must compile cleanly across configuration combinations.

## Test/build signals
Signals include successful builds with IPv6 and audit enabled/disabled, users compiling against the prototypes, iteration over lists with invalidated entries, and static analysis of RCU usage at call sites.
