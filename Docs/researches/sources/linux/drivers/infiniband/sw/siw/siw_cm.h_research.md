# Research: sources/linux/drivers/infiniband/sw/siw/siw_cm.h

## Purpose
`siw_cm.h` declares the SIW connection-management state model and public CM API. It provides the connection endpoint representation used by `siw_cm.c`, socket helper wrappers, MPA handshake state, CM work definitions, and macros that map SIW socket `sk_user_data` back to CEP/QP objects.

## Important APIs/Data Structures
- `enum siw_cep_state` defines endpoint states from idle/listening through connecting, MPA request/reply wait, RDMA mode, and closed.
- `struct siw_mpa_info` stores the parsed MPA request/reply header, v2 control data, private data pointer, and byte count for partial MPA reads.
- `struct siw_cep` binds IWCM ID, SIW device, QP, socket, listener linkage, endpoint lock/refcount/wait queue, work freelist, MPA negotiation values, and saved socket callbacks.
- `enum siw_work_type` and `struct siw_cm_work` define delayed work items used for accept, MPA read, LLP close, peer close, and MPA timeout.
- Inline helpers `getname_peer()`, `getname_local()`, and `ksock_recv()` wrap socket operations for CM paths.
- Public prototypes expose connect, accept, reject, listen create/destroy, CEP refcounting, CM work queueing, and CM subsystem init/exit.

## Control Flow
The header encodes CM lifecycle expectations: sockets point at CEPs through `sk_user_data`, CM callbacks resolve CEPs with `sk_to_cep()`, and established sockets can resolve QPs with `sk_to_qp()`. Work items hold CEP pointers and are queued by event callbacks. MPA timeout constants distinguish initiator wait for replies from responder wait for requests.

## Dependencies
The file depends on kernel socket/TCP types, `rdma/iw_cm.h`, and SIW forward declarations. The `struct siw_cep` definition assumes `struct siw_qp` is available indirectly through `siw.h` users, while the socket macros assume `sk_user_data` is only assigned to a valid CEP by SIW.

## Integration Points
`siw_cm.c` implements every prototype and owns the CEP state machine. `siw_qp.c` and `siw_qp_tx.c` use CM functions to drop LLP connections and send TERMINATE during QP errors. `siw_main.c` registers CM verbs callbacks through `ib_device_ops` and calls `siw_cm_init()`/`siw_cm_exit()`.

## Risks
The `sk_to_cep()` and `sk_to_qp()` macros trust socket user data, so callback installation and restoration order must be correct. CEP state values are used under locking in workqueue, socket callback, and user contexts; adding states requires auditing each switch in `siw_cm.c`. MPA timeout constants affect connection setup robustness and user-visible timeout behavior.

## Test/Build Signals
Build signals include all CM entry points matching RDMA core IWCM callback signatures. Runtime signals include correct transition through all `siw_cep_state` values, no stale `sk_user_data` after socket release, workqueue timeout delivery, and successful private-data propagation on connect request/reply events.
