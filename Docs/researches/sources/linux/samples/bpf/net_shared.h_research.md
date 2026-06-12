# Research: sources/linux/samples/bpf/net_shared.h

## Purpose
Provides small networking constants and byte-order helpers for BPF sample programs without pulling in full kernel networking headers.

## Important APIs/Data Structures
Defines protocol/address constants such as `AF_INET`, `ETH_P_IP`, `ETH_P_IPV6`, `ETH_P_ARP`, `IPPROTO_ICMPV6`, `TC_ACT_OK`, `TC_ACT_SHOT`, `IFNAMSIZ`, plus `bpf_ntohs` and `bpf_htons`.

## Control Flow
No runtime flow. Preprocessor checks compiler byte order and selects swap or identity conversions.

## Dependencies
Depends on compiler predefined `__BYTE_ORDER__`, `__ORDER_LITTLE_ENDIAN__`, and `__ORDER_BIG_ENDIAN__`.

## Integration Points
Included by network-oriented BPF samples that need stable constants under BPF compilation.

## Risks
Compilation fails intentionally if byte order macros are missing. Constants can drift from kernel headers if manually maintained.

## Test/Build Signals
Successful BPF sample compilation on little- and big-endian targets validates the byte-order branches.
