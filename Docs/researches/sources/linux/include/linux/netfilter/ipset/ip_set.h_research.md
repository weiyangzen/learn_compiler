# Research: sources/linux/include/linux/netfilter/ipset/ip_set.h

## Purpose
`ip_set.h` defines the kernel-side core interface for ipset set types, set instances, element extensions, netlink parsing/listing helpers, and the iptables/nftables-facing add/delete/test API. It is the central contract between generic ipset core code and concrete set-type implementations.

## Important APIs/Data Structures
- `enum ip_set_feature` describes element dimensions and behavior flags such as IP, port, MAC, name, interface, mark, nomatch, and dump-last behavior.
- `enum ip_set_extension`, `enum ip_set_ext_id`, `struct ip_set_ext_type`, and extension access macros describe optional timeout, counter, comment, and skbinfo data embedded in set elements.
- `struct ip_set_ext` carries user or packet-provided extension values for add/test/delete operations.
- `struct ip_set_adt_opt` bundles packet-family, dimension, direction/negation flags, command flags, and extensions for kernel add/delete/test calls.
- `struct ip_set_type_variant` is the set implementation callback table: kernel/user add-delete-test handlers, low-level ADT functions, resize, destroy, flush, expire, head/list, reference bracketing, set-equivalence, garbage-collector cancellation, and region-lock support.
- `struct ip_set_type` registers a set type with name, protocol, family, revision range, feature bits, create callback, netlink policies, and owning module.
- `struct ip_set` represents a concrete set instance with name, locks, references, type/variant, family, revision, extension offsets, timeout/default sizing, and type-specific data.

## Control Flow
Set-type modules register a `struct ip_set_type` with `ip_set_type_register()`. Creation populates a `struct ip_set`, chooses a variant, computes element and extension layout, and stores type-specific data. Packet paths from set match or SET target call `ip_set_test()`, `ip_set_add()`, or `ip_set_del()` with an `ip_set_adt_opt`; the active variant's `kadt` and low-level `adt[]` callbacks do the actual lookup or mutation. Netlink control paths call variant `uadt`, `head`, and `list` functions, with `uref` guarding list-private state when resizing may run concurrently. Timeout helpers convert user seconds to jiffies, detect expiration, and initialize element timeouts.

## Dependencies
The header depends on IPv4/IPv6 headers, netlink attributes, `linux/netfilter.h`, x_tables action parameters, vmalloc helpers, netlink helpers, and the UAPI ipset contract. It uses `union nf_inet_addr` and skb/header helpers for address extraction, so it is tied to netfilter and packet parsing infrastructure.

## Integration Points
The file is used by ipset type modules such as bitmap, hash, and list families, by xtables set match/target code, by generic ipset netlink command handlers, and by NAT/firewall rules that consult sets on packet traversal. Extension helpers integrate counters, comments, timeouts, and skb metadata with set element storage.

## Risks
Extension offsets are manual byte offsets into element storage, so alignment or size mistakes can corrupt elements. Timeout conversion must avoid permanent-entry sentinel collisions. Netlink attribute byte-order flags are explicitly checked; missing checks can parse host/network order incorrectly. Set variants must obey return conventions: negative errors, zero no-match/success, positive match. Concurrent resize/list/GC paths rely on variant callbacks and locks being correct.

## Test/Build Signals
Signals include building all ipset set types against this header, netlink create/add/delete/test/list tests for each extension combination, timeout expiration and garbage collection tests, comment destruction under RCU, resize during dump, and packet-path set match/SET target tests for IPv4 and IPv6.
