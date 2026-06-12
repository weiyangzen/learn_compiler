# Research: sources/linux/drivers/s390/net/qeth_l3.h

## Purpose
This header defines the qeth layer 3 address model and the public functions shared between L3 sysfs support and the L3 discipline implementation. It provides address matching, hashing, and initialization helpers for normal IP addresses, virtual IP addresses, takeover receive IPs, and IP address takeover entries.

## Important APIs/Data Structures
- `enum qeth_ip_types` distinguishes normal, VIPA, and RXIP addresses.
- `struct qeth_ipaddr` stores address type, protocol, multicast flag, dispatch flag, IP takeover marker, reference count, and IPv4 or IPv6 address/mask data.
- `struct qeth_ipato_entry` stores configured IP address takeover prefixes.
- Inline helpers initialize addresses, compare by IP or full identity, and compute a hash key.
- Public functions include routing setters, IPATO add/delete/update, HSUID modification, VIPA/RXIP modification, and address-to-string formatting.

## Control Flow
The header does not execute runtime logic beyond inline helpers. The helpers are used by `qeth_l3_main.c` to deduplicate and hash addresses and by `qeth_l3_sys.c` to expose address and IPATO sysfs data. `qeth_l3_addr_match_all()` assumes that protocol and base address already match and then compares type plus prefix/mask fields.

## Dependencies
The header depends on `qeth_core.h`, Linux hashtable support, IPv6 address helpers, and qeth protocol/version definitions. It also depends on the qeth core definition of dispatch flags and card structures.

## Integration Points
This header is the contract between L3 sysfs parsing and L3 runtime programming. It defines the structures stored in `card->ip_htable`, multicast receive-mode caches, and `card->ipato.entries`. It also provides the declarations used by sysfs attributes for route, IPATO, VIPA, RXIP, and HSUID control.

## Risks
Address matching rules are subtle because normal addresses can share IPs only when masks match, while VIPA/RXIP entries always use zero masks. Changes to the struct layout or matching rules can affect deduplication, reference counting, and takeover eligibility. Hashing only by IP means collision resolution relies on correct full matching in the callers.

## Test/Build Signals
Build signals are successful compilation of L3 main and sysfs files. Runtime signals include correct registration and deregistration of IPv4 and IPv6 addresses, VIPA/RXIP sysfs behavior, IPATO prefix matching and inversion behavior, and stable handling of duplicate normal addresses through reference counts.
