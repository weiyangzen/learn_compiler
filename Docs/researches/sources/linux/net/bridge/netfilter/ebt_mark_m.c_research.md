# Research: sources/linux/net/bridge/netfilter/ebt_mark_m.c

## Purpose
This file implements the legacy ebtables `mark_m` match, which tests `skb->mark` using exact masked equality or OR-style mask presence.

## Important APIs/data structures
The module registers `struct xt_match ebt_mark_mt_reg` and consumes `struct ebt_mark_m_info`. Fields include `mark`, `mask`, `invert`, and `bitmask`, with optional compat conversion for 32-bit userspace.

## Control flow
Packet matching checks whether `EBT_MARK_OR` is set. OR mode returns whether any masked bit is present, XORed with `invert`; normal mode compares `(skb->mark & mask)` with `mark`, also XORed with `invert`. Validation rejects unknown bits, simultaneous OR and AND mode bits, and an empty bitmask.

## Dependencies
It depends on xtables, bridge ebtables, skb mark storage, UAPI `ebt_mark_m.h`, and optional xtables compat support.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_MARK` and pairs naturally with `ebt_mark.c` or other netfilter mark producers.

## Risks
Ambiguous mode combinations must remain invalid. The match uses boolean XOR with `invert`, so userspace must supply `invert` as a boolean-compatible value. Compat field widths must preserve mark and mask data.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_MARK`. Runtime checks should cover exact masked matches, OR matches, inversion, invalid empty bitmask, invalid OR+AND combination, and interoperability with the mark target.
