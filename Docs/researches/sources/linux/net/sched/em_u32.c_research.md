# Research: sources/linux/net/sched/em_u32.c

## Purpose
`em_u32.c` implements `TCF_EM_U32`, a compact extended match derived from the u32 classifier. It compares one 32-bit packet word with a configured value and mask.

## Important APIs and Data Structures
- `em_u32_ops` registers the ematch kind and declares fixed `datalen` of `sizeof(struct tc_u32_key)`.
- `struct tc_u32_key` supplies offset, offset mask, expected value, and mask.
- `struct tcf_pkt_info` can override the base pointer and provide `nexthdr` bits for offset adjustment.

## Control Flow
The ematch core copies the fixed key data. `em_u32_match()` starts from the skb network header, optionally switches to `info->ptr`, adds `(info->nexthdr & key->offmask)` when packet info is provided, then adds `key->off`. It validates that four bytes are accessible and returns true when `((*word ^ val) & mask) == 0`.

## Dependencies
The module depends on skb network-header access, TC offset validation, `tc_u32_key` definitions, and generic ematch registration.

## Integration Points
It is a low-overhead predicate for ematch expression trees and can be combined with other ematches using the boolean engine in `ematch.c`.

## Risks
The code dereferences the 32-bit word as `__be32 *` after validating range; callers must provide offsets that are acceptable for the target architecture and packet layout. Packet-info offset behavior differs from the default network-header base. No custom dump/change callbacks exist, so generic core behavior is used.

## Test/Build Signals
Build signal is registration of `TCF_EM_U32`. Runtime tests should cover network-header matching, `tcf_pkt_info` base override, `offmask` adjustment, short packet rejection, mask/value match and mismatch, inversion, and compound expression evaluation.
