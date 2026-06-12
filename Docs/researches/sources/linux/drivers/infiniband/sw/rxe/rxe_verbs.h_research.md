# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_verbs.h

## Purpose
`rxe_verbs.h` defines the core RXE object model used by the software RoCE driver. It embeds RDMA core objects, RXE pool elements, queue state, requester/completer/responder state, memory region/window state, multicast membership, port state, and the top-level RXE device.

## Important APIs/Data Structures
- Inline helpers include `pkey_match()`, `psn_compare()`, object container converters, `rxe_ib_device_get_netdev()`, and `rxe_counter_inc()`.
- Object structs include `rxe_ucontext`, `rxe_pd`, `rxe_ah`, `rxe_cq`, `rxe_srq`, `rxe_qp`, `rxe_mr`, `rxe_mw`, `rxe_mcg`, `rxe_mca`, `rxe_port`, and `rxe_dev`.
- Requester/completer/responder state lives in `rxe_req_info`, `rxe_comp_info`, `rxe_resp_info`, `enum resp_states`, and `struct resp_res`.
- Access masks and MR/MW state enums define supported permissions and lifecycle states.

## Control Flow
The header has no standalone flow, but the structures shape all RXE execution. Verbs create objects that embed RDMA core objects plus RXE-private state. QP send and receive tasks read and update `req`, `comp`, and `resp`. Pools track object lifetime through embedded `elem` fields. MR/MW state governs local and remote access checks.

## Dependencies
It depends on interrupt/workqueue headers, RXE pool/task/counter headers, RDMA core object definitions, and RXE parameter constants used in embedded fixed-size arrays.

## Integration Points
Almost every RXE C file consumes this header through `rxe.h` or directly. `rxe_verbs.c` registers object sizes matching these structures; `rxe_pool.c` uses the embedded pool elements; requester/responder/network paths use QP and MR state.

## Risks
This is a shared contract header: field layout, embedded object names, and state semantics affect the whole driver. PSN comparison uses signed wraparound logic. Access mask definitions must stay synchronized with supported verb implementations. Embedded fixed arrays, such as SRQ WQE SGEs, depend on max constants.

## Test/Build Signals
Build catches many layout and container errors through `INIT_RDMA_OBJ_SIZE` and compiler references. Runtime signals include object lifecycle, QP protocol operation, MR/MW permissions, multicast membership, and hardware counter increments.
