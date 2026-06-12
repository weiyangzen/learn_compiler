# Research: sources/linux/tools/testing/selftests/bpf/xdp_metadata.h

## Purpose
This header defines Ethernet protocol constants and the metadata layout used by XDP metadata tests. It is the shared contract for metadata validity bits and fields placed adjacent to packet data.

## Important APIs/data structures
- Fallback protocol definitions for `ETH_P_IP`, `ETH_P_IPV6`, `ETH_P_8021Q`, and `ETH_P_8021AD`.
- `BIT(nr)` fallback macro and `XDP_CHECKSUM_MAGIC`.
- `enum xdp_meta_field` defines validity bits for timestamp, RSS, and VLAN-tag metadata.
- `struct xdp_meta` stores RX timestamp values/errors, XDP timestamp, RSS hash/type/errors, VLAN protocol/TCI/errors, and a `hint_valid` bitmask.

## Control flow
There is no control flow. BPF programs populate `struct xdp_meta` before packet data, and userspace readers such as `xdp_hw_metadata.c` inspect `hint_valid` bits before printing corresponding fields.

## Dependencies
It depends on Linux fixed-width types and consumers agreeing on the placement and size of the metadata block relative to packet data.

## Integration points
It integrates BPF-side XDP metadata extraction with userspace AF_XDP validation. It is also used as a stable layout for interpreting metadata in test packets.

## Risks
- Layout changes require coordinated BPF and userspace updates.
- Missing include guards are mitigated by `#pragma once`, but portability depends on compiler support for that pragma.
- The fallback protocol constants must remain consistent with kernel headers.

## Test/build signals
Build signal is successful inclusion by BPF/userspace metadata tests. Runtime signal is userspace correctly recognizing `hint_valid` fields and printing metadata or error codes without misaligned reads.
