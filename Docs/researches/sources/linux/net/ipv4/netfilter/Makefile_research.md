# Research: sources/linux/net/ipv4/netfilter/Makefile

## Purpose
Maps IPv4/ARP netfilter Kconfig symbols to object files built into vmlinux or modules. It is the build glue for defrag, socket/tproxy, reject/dup, NAT helpers, nf_tables IPv4 modules, legacy iptables tables, legacy arptables tables, matches, and targets.

## Important APIs/Data Structures
This is kbuild metadata. Key entries include `obj-$(CONFIG_NF_DEFRAG_IPV4) += nf_defrag_ipv4.o`, `obj-$(CONFIG_IP_NF_IPTABLES_LEGACY) += ip_tables.o`, table modules such as `iptable_filter.o`, `iptable_mangle.o`, `iptable_nat.o`, `iptable_raw.o`, `iptable_security.o`, ARP modules `arp_tables.o`, `arpt_mangle.o`, `arptable_filter.o`, targets `ipt_ECN.o`, `ipt_REJECT.o`, `ipt_SYNPROXY.o`, matches `ipt_ah.o`, `ipt_rpfilter.o`, and composite `nf_nat_snmp_basic-y`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` expression and includes the matching object as built-in or module according to the symbol value. Composite objects list their constituent generated or source objects before the final module entry.

## Dependencies
Depends on symbols defined in the local Kconfig and broader netfilter Kconfig files. The `nf_nat_snmp_basic` composite depends on ASN.1-generated code and its main implementation object.

## Integration Points
Directly ties configuration to compilation and module names. User-facing module aliases and Kconfig help text assume these object names. The build order groups core helpers first, nf_tables modules next, then legacy iptables/arptables modules.

## Risks
If a Kconfig symbol is renamed without updating this file, features silently stop building. If an object is listed under too-broad a symbol, it can compile without required headers or runtime infrastructure. Composite object ordering must remain valid for generated ASN.1 files.

## Test/Build Signals
Allmodconfig should build every listed object. Targeted configs should confirm module names for `ip_tables`, `iptable_filter`, `iptable_nat`, `arp_tables`, `nf_defrag_ipv4`, `nf_dup_ipv4`, and `nf_nat_h323`. Missing symbol/object mismatches show up as absent modules or unresolved references.
