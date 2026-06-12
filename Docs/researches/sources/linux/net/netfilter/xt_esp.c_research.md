# Research: sources/linux/net/netfilter/xt_esp.c

## Purpose
`xt_esp.c` implements the `esp` match for IPsec ESP packets. It filters packets by ESP SPI range.

## Important APIs/data structures
The module consumes `struct xt_esp`, primarily the `spis` range and inversion flags. `spi_match()` performs range comparison; `esp_mt()` reads the ESP header and evaluates the SPI predicate; `esp_mt_check()` validates inversion flags. `esp_mt_reg[]` registers IPv4 and IPv6 protocol-specific matches.

## Control flow
Packet matching rejects non-initial fragments, reads `struct ip_esp_hdr` from the transport offset, sets `par->hotdrop` on unreadable headers, and compares the network-order SPI after conversion. Rule insertion rejects unknown inversion flags.

## Dependencies
Dependencies include x_tables, skbuff header access, IPsec ESP header definitions, and IPv4/IPv6 registration.

## Integration points
Aliases `ipt_esp` and `ip6t_esp` expose the match to userspace. The registered protocol is ESP, so it composes with IPsec policy and packet classification rules.

## Risks
ESP payload is encrypted, so only the unencrypted SPI field can be inspected. Fragment and tiny-header behavior is security-sensitive because accepting malformed first fragments could bypass SPI rules.

## Test/build signals
Build requires ESP header definitions and xtables. Tests should exercise SPI ranges, inversion, invalid invflags, IPv4 and IPv6 registration, non-initial fragments, and truncated ESP headers causing hotdrop.
