# Research: sources/linux/net/netfilter/xt_nfacct.c

## Purpose
`xt_nfacct.c` implements the `nfacct` match, connecting xtables packets to the extended netfilter accounting infrastructure.

## Important APIs/data structures
The match consumes `struct xt_nfacct_match_info`, storing an accounting object pointer and name. `nfacct_mt()` updates accounting and checks quota state. Check and destroy functions acquire and release named nfacct references.

## Control flow
Rule insertion looks up the named accounting object and stores a pointer in match info. Packet matching accounts the packet and tests whether the object is over quota, applying inversion as configured. Rule deletion releases the object reference.

## Dependencies
Dependencies include x_tables and `nfnetlink_acct` APIs for named accounting objects.

## Integration points
Aliases `ipt_nfacct` and `ip6t_nfacct` expose the module. It links iptables policy to accounting objects that may be managed by userspace.

## Risks
Rules depend on named accounting objects existing at insertion time. Accounting state is shared and mutable, so traffic through other rules can change match results.

## Test/build signals
Build requires nfacct support. Tests should create/delete accounting objects, insert IPv4/IPv6 rules, verify packet/byte accounting, test under/over quota behavior, inversion, and reference release on destroy.
