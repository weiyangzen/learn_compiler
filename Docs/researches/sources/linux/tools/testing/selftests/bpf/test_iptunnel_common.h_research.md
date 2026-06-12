# Research: sources/linux/tools/testing/selftests/bpf/test_iptunnel_common.h

## Purpose
This header defines shared data structures for IP tunnel BPF selftests. It captures a virtual IP key and tunnel metadata payload used by user space and BPF-side programs.

## Important APIs/Data Structures
`MAX_IPTNL_ENTRIES` limits map capacity to 256 entries. `struct vip` stores protocol family, tunnel protocol, destination port, and destination IPv4/IPv6 address union. `struct iptnl_info` stores source and destination tunnel addresses plus tunnel metadata such as family, tunnel type, and key.

## Control Flow
There is no runtime control flow. The header supplies a common ABI for map keys and values.

## Dependencies
It includes `<linux/types.h>` for fixed-width kernel integer types such as `__u16`, `__u32`, and `__u64`.

## Integration Points
The header is an integration contract between IP tunnel selftest user programs and BPF programs. Both sides must agree on struct layout, address family interpretation, and map sizing.

## Risks
Changing field order or width will break BPF map ABI compatibility. Padding and alignment matter because values are exchanged across user/kernel and BPF boundaries. The address union requires callers to match `family` with the active member.

## Test/Build Signals
Build success confirms type availability. Runtime validation comes from IP tunnel tests that populate maps with these structs and observe packet/tunnel behavior.
