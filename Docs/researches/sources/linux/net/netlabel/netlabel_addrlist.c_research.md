# Research: sources/linux/net/netlabel/netlabel_addrlist.c

## Purpose
`netlabel_addrlist.c` implements ordered IPv4 and IPv6 address-list helpers for the NetLabel subsystem. These lists store address/mask entries used by NetLabel mapping code and provide audit formatting helpers.

## Important APIs/data structures
The file implements functions declared in `netlabel_addrlist.h`: `netlbl_af4list_search()`, `netlbl_af4list_search_exact()`, `netlbl_af4list_add()`, removal helpers, and audit helpers. IPv6 equivalents are compiled when `CONFIG_IPV6` is enabled. Entries are `struct netlbl_af4list` and `struct netlbl_af6list`.

## Control flow
Search functions iterate RCU-protected lists and return the first valid matching entry. Add functions reject exact duplicates and insert entries sorted by mask specificity so common searches find the most specific match first. Remove functions mark entries invalid and unlink with RCU list deletion. Audit helpers print addresses and prefix lengths to an audit buffer when audit support is enabled.

## Dependencies
Dependencies include Linux list/RCU APIs, IPv4/IPv6 address helpers, audit logging, byte-order helpers, and the local header `netlabel_addrlist.h`.

## Integration points
The functions are utility APIs for other NetLabel components such as domain hash and protocol mapping code. Callers are responsible for external locking and RCU read-side protection as documented in function comments.

## Risks
Correct list ordering is essential for longest-prefix style behavior. Removed entries remain visible to RCU readers until grace periods complete, so callers must honor lifetime rules. Audit prefix calculation assumes contiguous masks.

## Test/build signals
Build requires NetLabel and optional IPv6/audit configs. Tests should cover duplicate rejection, sorted insertion by mask, exact and masked searches, removal and invalid flag behavior, RCU-safe iteration, IPv6-enabled/disabled builds, and audit output for full and partial masks.
