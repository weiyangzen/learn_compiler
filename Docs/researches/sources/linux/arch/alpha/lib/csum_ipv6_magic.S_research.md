# Research: sources/linux/arch/alpha/lib/csum_ipv6_magic.S

## Purpose
Implements the Alpha assembly version of `csum_ipv6_magic`, computing the IPv6 pseudo-header checksum with explicit misalignment handling.

## Important APIs/Data Structures
- Exported symbol: `csum_ipv6_magic`.
- Operates on source/destination `struct in6_addr` pointers plus `len`, `proto`, and incoming checksum arguments.
- Uses Alpha unaligned load and extract instructions such as `ldq_u`, `extql`, and `extqh`.

## Control Flow
The function loads the 128-bit source and destination addresses in misalignment-safe pieces, byte-swaps `len` and `proto` into network-order contribution form, accumulates all 64-bit pieces plus the incoming checksum, then repeatedly folds the wide sum down to 16 bits and complements the result.

## Dependencies
- Linux export support.
- Callers in the networking stack expecting Alpha's architecture-specific checksum primitive.

## Integration Points
- Consumed by IPv6 transport checksum code.
- Selected by the Alpha lib build unless an EV6-specific replacement is used.

## Risks
- Manual byte-swapping and fold logic are compact but subtle; any arithmetic bug corrupts all IPv6 transport checksums.
- Misalignment handling adds extra load/merge complexity beyond the core checksum algorithm.

## Test/Build Signals
- Build exports `csum_ipv6_magic`.
- Runtime validation is successful IPv6 TCP/UDP checksum verification across aligned and misaligned header buffers.
