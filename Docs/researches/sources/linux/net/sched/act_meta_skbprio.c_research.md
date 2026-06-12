# Research: sources/linux/net/sched/act_meta_skbprio.c

## Purpose
`act_meta_skbprio.c` provides the IFE metadata adapter for `skb->priority`. It lets tc IFE encode packet priority into metadata and decode that priority back into the skb on the far side.

## Important APIs/Data Structures
The main data structure is `ife_prio_ops`, a `struct tcf_meta_ops` with `metaid = IFE_META_PRIO`, `metatype = NLA_U32`, and metadata name `skbprio`. Its hooks are `skbprio_check()`, `skbprio_encode()`, and `skbprio_decode()`.

Generic helpers handle most storage and netlink work: `ife_check_meta_u32()`, `ife_encode_meta_u32()`, `ife_get_meta_u32()`, and `ife_alloc_meta_u32()`. The decode hook reads a 32-bit payload and assigns `skb->priority = ntohl(ifeprio)`.

## Control Flow
At module load, `ifeprio_init_module()` registers `ife_prio_ops` with the IFE metadata registry. During packet processing, IFE calls the check hook to decide whether configured priority metadata is present, then calls encode or decode depending on direction. Cleanup unregisters the metadata operation.

## Dependencies
The file depends on Linux skb fields, netlink attribute typing, and the tc IFE metadata API. It does not allocate custom private state beyond what the IFE helper allocation path provides.

## Integration Points
`MODULE_ALIAS_IFE_META("skbprio")` exposes the metadata implementation for autoload. The operation table is consumed by the IFE action implementation and by user-space tc configuration that asks for `skbprio` metadata.

## Risks
The decode hook trusts the metadata buffer shape supplied by the IFE core. Priority values are copied as raw `u32` without semantic validation, so downstream qdisc/classifier behavior can change immediately after decode. Unlike the mark and tc-index modules, this ops table does not set explicit `.release` or `.validate` callbacks, relying on the framework/default behavior for the simple u32 metadata path.

## Test/Build Signals
Build signals include module compilation and alias generation for `skbprio`. Runtime tests should configure IFE with priority metadata, send packets with known `skb->priority`, and confirm the decoded skb priority is restored. Netlink tests should also cover invalid metadata lengths through the IFE core.
