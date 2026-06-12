# Research: sources/linux/net/sched/act_meta_mark.c

## Purpose
`act_meta_mark.c` is a small Inter-FE (IFE) metadata module that serializes and restores `skb->mark` as named tc IFE metadata. It lets the IFE action carry the 32-bit skb mark across an encapsulated forwarding boundary and then apply it back to the receiving skb.

## Important APIs/Data Structures
The core object is `ife_skbmark_ops`, a `struct tcf_meta_ops` registered under `IFE_META_SKBMARK` with netlink type `NLA_U32` and name `skbmark`. The encode, decode, and presence hooks are `skbmark_encode()`, `skbmark_decode()`, and `skbmark_check()`.

The module relies on generic IFE helpers: `ife_encode_meta_u32()`, `ife_check_meta_u32()`, `ife_get_meta_u32()`, `ife_alloc_meta_u32()`, `ife_release_meta_gen()`, and `ife_validate_meta_u32()`. `skbmark_decode()` explicitly converts the received network-order value through `ntohl()` before assigning `skb->mark`.

## Control Flow
Module initialization calls `register_ife_op(&ife_skbmark_ops)`. Runtime encoding reads `skb->mark` into a local `u32` and delegates size/layout work to the common IFE u32 encoder. Runtime decoding treats the metadata payload as a 32-bit value, converts byte order, and writes it to `skb->mark`. Cleanup unregisters the metadata operation.

## Dependencies
This file depends on the tc IFE metadata framework in `<net/tc_act/tc_ife.h>`, skb definitions, netlink attribute typing, and module registration. It has no per-network state and no direct packet scheduling action registration of its own.

## Integration Points
The exported integration point is `MODULE_ALIAS_IFE_META("skbmark")`, which allows module autoload for IFE metadata named `skbmark`. The `tcf_meta_ops` table plugs into IFE action encoding/decoding and uses the common IFE u32 allocation and validation path for netlink configuration.

## Risks
The decode path assumes the metadata payload is at least a 32-bit value; validation is expected to occur in the IFE core before decode. Endianness must remain consistent with `ife_encode_meta_u32()` because decode uses `ntohl()`. The module overwrites `skb->mark` unconditionally when metadata is present, so policy ordering around mark consumers matters.

## Test/Build Signals
Useful build signals are successful compilation with `CONFIG_NET_ACT_IFE` metadata support and module alias generation for `skbmark`. Functional signals are tc IFE tests that encode a marked skb and confirm the receiving side observes the same `skb->mark`, plus negative netlink validation for malformed u32 metadata.
