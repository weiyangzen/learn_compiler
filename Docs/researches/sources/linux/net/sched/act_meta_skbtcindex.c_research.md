# Research: sources/linux/net/sched/act_meta_skbtcindex.c

## Purpose
`act_meta_skbtcindex.c` implements IFE metadata transport for `skb->tc_index`. It serializes the 16-bit traffic-control index into an IFE metadata element and restores it on decode.

## Important APIs/Data Structures
The central table is `ife_skbtcindex_ops`, a `struct tcf_meta_ops` with `metaid = IFE_META_TCINDEX`, netlink type `NLA_U16`, metadata name `tc_index`, and module alias `tcindex`. The callbacks are `skbtcindex_encode()`, `skbtcindex_decode()`, and `skbtcindex_check()`.

The module uses the IFE u16 helper set: `ife_encode_meta_u16()`, `ife_check_meta_u16()`, `ife_get_meta_u16()`, `ife_alloc_meta_u16()`, `ife_release_meta_gen()`, and `ife_validate_meta_u16()`. The decode hook converts with `ntohs()` before writing `skb->tc_index`.

## Control Flow
Initialization registers the metadata ops with `register_ife_op()`. Encoding reads `skb->tc_index`, passes it to the common u16 encoder, and lets the IFE core place it in the metadata stream. Decoding reads the u16 payload and updates the skb. Module exit unregisters the operation.

## Dependencies
This module depends on the IFE action metadata registry, skb fields, netlink attribute typing, and standard module init/exit support. It has no qdisc or pernet registration.

## Integration Points
The operation is looked up by IFE metadata ID and by the `tcindex` alias. It integrates with tc filter/action setups that preserve `tc_index` across IFE encapsulation.

## Risks
Payload length and type safety depend on the IFE validation path. The implementation declares a local `u32 ifetc_index` in the encoder but sends it through the u16 helper, so correctness depends on `skb->tc_index` staying in the expected 16-bit range. Decode overwrites `skb->tc_index` unconditionally when metadata is decoded.

## Test/Build Signals
Build coverage should confirm the metadata module compiles with IFE support and exposes `MODULE_ALIAS_IFE_META("tcindex")`. Functional tests should encode a packet with a nonzero `tc_index`, decode it, and verify the restored value and byte order.
