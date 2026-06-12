# Research: sources/linux/net/bridge/netfilter/ebt_mark.c

## Purpose
This file implements the legacy ebtables `mark` target, which modifies `skb->mark` for bridge packets using set, OR, AND, or XOR operations.

## Important APIs/data structures
The module registers `struct xt_target ebt_mark_tg_reg` and consumes `struct ebt_mark_t_info`. The target encodes both mark operation and ebtables verdict in `info->target`.

## Control flow
At runtime the target decodes the mark operation from the high bits of `target`, applies it to `skb->mark`, and returns the ebtables verdict bits. Validation rejects base-chain `EBT_RETURN`, invalid verdicts, and unknown mark operations. Compat helpers translate the mark and target fields for 32-bit userspace.

## Dependencies
It depends on xtables, bridge ebtables, skb mark storage, UAPI `ebt_mark_t.h`, and optional xtables compat support.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_MARK_T` and can be used in any legacy ebtables chain because changing `skb->mark` does not alter frame contents.

## Risks
The combined operation/verdict encoding is easy to mis-handle; validation must mask with `EBT_VERDICT_BITS` consistently. Compat conversion must preserve unsigned mark width across ABIs.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_MARK_T` and compat support where applicable. Runtime tests should cover set, OR, AND, XOR, each legal verdict, invalid operation rejection, base-chain return rejection, and matching the resulting mark with `mark_m`.
