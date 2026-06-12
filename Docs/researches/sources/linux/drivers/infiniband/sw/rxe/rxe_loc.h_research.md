# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_loc.h

## Purpose
`rxe_loc.h` is RXE's internal cross-module declaration header. It publishes local helpers for AV, CQ, multicast, mmap, MR, MW, net, QP, SRQ, tasks, ICRC, responder/completer queues, and ODP stubs.

## Important APIs/Data Structures
The header declares most inter-file RXE functions in this subset and beyond it, including `rxe_cq_post`, `rxe_mr_copy`, `copy_data`, `lookup_mr`, `rxe_bind_mw`, `rxe_qp_*`, `rxe_srq_*`, `rxe_completer`, `rxe_requester`, `rxe_sender`, `rxe_receiver`, and ICRC helpers. It defines `struct rxe_mmap_info` and inline helpers `qp_num`, `qp_type`, `qp_state`, `qp_mtu`, `is_odp_mr`, `rxe_advance_resp_resource`, and `wr_opcode_mask`.

## Control Flow
Inline helpers expose common fast paths for QP attribute access, MTU selection, ODP checks, responder resource ring advancement, opcode capability lookup, and no-ODP fallbacks returning `-EOPNOTSUPP` or unsupported response states.

## Dependencies
It depends on RXE object definitions from included umbrella headers, RDMA uverbs types for ODP advise, MMU notifier types when ODP is enabled, and opcode metadata.

## Integration Points
This header is the contract between RXE translation units. It also hides optional ODP implementation behind config-dependent declarations/stubs so callers can compile in both configurations.

## Risks
Because it declares broad internal APIs, drift between declaration and implementation breaks builds. Inline helpers such as `qp_mtu` and ODP stubs encode policy used by many files. The `wr_opcode_mask` helper assumes opcode indexes are valid for `rxe_wr_opcode_info`.

## Test/Build Signals
Successful full RXE build validates declarations and config-dependent ODP paths. Runtime tests across QP, MR/MW, CQ, multicast, mmap, requester/responder/completer, and ODP-disabled builds validate the cross-module contracts.
