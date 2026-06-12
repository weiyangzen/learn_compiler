# Research: sources/linux/net/netfilter/nft_reject.c

## Purpose
`nft_reject.c` provides shared reject expression helpers used by family-specific nftables reject modules. It validates reject netlink attributes, dumps reject state, validates common inet hooks, and maps abstract ICMPX reject codes to IPv4 and IPv6 protocol-specific ICMP codes.

## Important APIs/Data Structures
The exported `nft_reject_policy` describes `NFTA_REJECT_TYPE` and `NFTA_REJECT_ICMP_CODE`. Exported helpers include `nft_reject_validate()`, `nft_reject_init()`, `nft_reject_dump()`, `nft_reject_icmp_code()`, and `nft_reject_icmpv6_code()`. The expression private data is `struct nft_reject`, defined in the shared netfilter reject header.

## Control Flow
Initialization requires a reject type. For ICMP and ICMPX unreachable types it also requires an ICMP code, validates ICMPX code bounds, and stores the code. TCP reset requires no code. Unsupported types fail with `-EINVAL`. Dumping emits the type and emits the ICMP code only for unreachable-style rejects. The ICMPX mapping functions bounds-check code values and return conservative default no-route codes on invalid input.

## Dependencies
The file depends on nf_tables expression helpers, netlink policy support, shared `nft_reject.h`, Linux ICMP/ICMPv6 constants, and module symbol export support.

## Integration Points
Family-specific modules such as inet and netdev reject include this shared implementation through exported symbols. The common hook validator accepts local-in, forward, local-out, and prerouting; family-specific modules may extend or narrow that set.

## Risks
This file does not transmit packets itself; correctness depends on callers using the parsed type/code consistently for their family. ICMPX codes are checked, but family-specific ICMP unreachable codes are accepted as raw values here. Hook validation in specialized modules can differ from this common helper, so integration tests need to target the actual registered expression type.

## Test/Build Signals
Build should confirm exported symbols resolve for reject family modules. Tests should cover missing type, missing ICMP code, invalid reject type, invalid ICMPX code, TCP reset with no code, dump output for each type, and IPv4/IPv6 ICMPX mapping defaults.
