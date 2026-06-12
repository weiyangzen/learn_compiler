# Research: sources/linux/include/net/netfilter/nft_reject.h

## Purpose
Defines shared nftables reject expression state, parsing/dumping helpers, validation, and ICMP/ICMPv6 code validation.

## Important APIs/Data Structures
`struct nft_reject` stores reject type and ICMP code. `nft_reject_policy` describes netlink attributes. APIs validate expression placement, initialize from attributes, dump state, and validate IPv4 or IPv6 ICMP codes.

## Control Flow
Control plane parses reject type/code into private expression state. Rule validation ensures the reject action is legal for the chain context. Packet-path family-specific reject implementations use the stored type/code to send the proper response or drop behavior.

## Dependencies
Depends on nf_tables, netlink policies, UAPI nftables reject type constants, and ICMP code namespaces.

## Integration Points
Shared by IPv4, IPv6, inet, and bridge nft reject expression implementations that need common parse and validation logic.

## Risks
ICMP code validation must be family-specific. Reject actions can be invalid in some hook contexts or for malformed packets, so validation and runtime checksum screening need to align.

## Test/Build Signals
Build signals include family reject modules resolving shared helpers. Runtime signals include accepted valid reject expressions, rejected bad ICMP codes, and accurate netlink dump output.
