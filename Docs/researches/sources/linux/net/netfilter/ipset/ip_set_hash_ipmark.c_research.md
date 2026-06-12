# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ipmark.c

## Purpose
This file implements the `hash:ip,mark` ipset type. It stores packet IP address plus skb mark as a two-dimensional key and supports both IPv4 and IPv6 families through generated hash-set variants.

## Important APIs/Data Structures
The IPv4 element is `struct hash_ipmark4_elem` with `__be32 ip` and host-order `u32 mark`; the IPv6 element is `struct hash_ipmark6_elem` with `union nf_inet_addr ip` and `u32 mark`. `hash_ipmark*_data_equal`, `hash_ipmark*_data_list`, and `hash_ipmark*_data_next` provide the callbacks consumed by `ip_set_hash_gen.h`. The registered `struct ip_set_type hash_ipmark_type` exposes `hash:ip,mark`, `IPSET_TYPE_IP | IPSET_TYPE_MARK`, `IPSET_DIM_TWO`, markmask create policy, extension attributes, and bucket-size/initval revision support.

## Control Flow
Kernel packet operations enter `hash_ipmark4_kadt` or `hash_ipmark6_kadt`, copy the selected packet address, mask `skb->mark` with `h->markmask`, and dispatch to the generated `adt` handler. Userspace operations enter `hash_ipmark*_uadt`, validate netlink attributes, parse IP and mark, load extensions, and call add/delete/test. IPv4 add/delete can expand `IP_TO` or `CIDR` ranges, saving `h->next.ip` and returning `-ERANGE` when the range exceeds `IPSET_MAX_RANGE`; IPv6 rejects ranges and only accepts `/128` when CIDR is supplied.

## Dependencies
The module depends on ipset core headers, `pfxlen.h`, `ip_set_hash.h`, netlink helpers, IPv4/IPv6 address helpers, jhash/random support, and the shared generated implementation in `ip_set_hash_gen.h`.

## Integration Points
`module_init` registers the type with `ip_set_type_register`; `module_exit` runs `rcu_barrier()` and unregisters it. iptables/nftables set matches use `kadt`, while ipset userspace commands use the netlink `create_policy` and `adt_policy`.

## Risks
Incorrect byte-order handling of `MARK` or address range endpoints would create unmatchable entries. Markmask can collapse many marks to zero; IPv4 explicitly rejects the all-zero `(ip, mark)` element in userspace range handling. Large IPv4 ranges depend on retry state in `h->next`.

## Test/Build Signals
Build coverage comes from compiling the ipset hash modules and resolving generated symbols from `ip_set_hash_gen.h`. Behavioral signals include creating `hash:ip,mark` sets with markmask, adding IPv4 ranges and IPv6 single entries, listing entries, testing duplicate handling with `IPSET_FLAG_EXIST`, and verifying module load/unload.
