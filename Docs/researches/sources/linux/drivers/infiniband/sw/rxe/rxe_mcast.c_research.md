# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_mcast.c

## Purpose
`rxe_mcast.c` implements RXE multicast group management. It maps multicast GIDs to netdev multicast MAC filters, stores multicast groups in an RB tree, and tracks QP attachments through per-group lists.

## Important APIs/Data Structures
Public APIs are `rxe_lookup_mcg`, `rxe_cleanup_mcg`, `rxe_attach_mcast`, and `rxe_detach_mcast`. Important structures include `struct rxe_mcg` for multicast groups, `struct rxe_mca` for QP attachments, `rxe->mcg_tree`, `rxe->mcg_lock`, `mcg->qp_list`, and atomic counters for group and attachment limits.

## Control Flow
Attaching looks up or allocates an MCG, enforces group limits, inserts new groups into the RB tree under lock, adds the corresponding Ethernet multicast address to the netdev, then attaches the QP if not already present. Attachment allocates an MCA, enforces per-group and total attachment limits, takes a QP ref, and links it to the group list. Detach looks up the MCG, removes the matching MCA, drops counters and QP ref, and destroys the MCG when the last QP leaves. MCG destruction removes the netdev multicast address and removes the group from the RB tree before dropping its tree reference.

## Dependencies
The file depends on RXE device/QP definitions, Linux RB trees, krefs, list APIs, atomic counters, netdev multicast APIs, `rxe_ib_device_get_netdev`, and IPv6 multicast-to-Ethernet mapping.

## Integration Points
Verbs attach/detach multicast operations call these functions. RXE receive paths use `rxe_lookup_mcg` to replicate multicast packets to attached QPs. Netdev multicast filter programming integrates with the underlying Ethernet device.

## Risks
The speculative allocation plus re-check pattern avoids sleeping under lock but requires careful counter rollback. There is a suspicious error path in `rxe_get_mcg`: if `rxe_mcast_add` fails after tree insertion, it frees `mcg` directly instead of using the normal tree removal path, which should be reviewed with current source context. Refcount/tree/list lifetimes are the main correctness risk.

## Test/Build Signals
Signals include attach/detach verbs, duplicate attach idempotence, per-group and total attachment limit tests, multicast receive replication, netdev multicast address add/delete observation, concurrent attach/detach, and module unload with empty `mcg_tree`.
