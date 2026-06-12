# Research: sources/linux/drivers/infiniband/sw/rxe/Makefile

## Purpose
`Makefile` defines how the RXE soft-RoCE driver is built into the `rdma_rxe` object/module.

## Important APIs/Data Structures
The build target is `rdma_rxe.o`, controlled by `CONFIG_RDMA_RXE`. The object list includes core device, requester, responder, receiver, pool, queue, verbs, AV, SRQ, QP, CQ, MR, MW, opcode, mmap, ICRC, multicast, task, net, hardware counters, and namespace objects. `rxe_odp.o` is included only when `CONFIG_INFINIBAND_ON_DEMAND_PAGING` is enabled.

## Control Flow
Build control flow is declarative. Kbuild aggregates the listed objects into the module or built-in driver, and conditionally adds ODP support.

## Dependencies
This file depends on Kbuild conventions and config symbols `CONFIG_RDMA_RXE` and `CONFIG_INFINIBAND_ON_DEMAND_PAGING`.

## Integration Points
It connects Kconfig selection to the actual RXE implementation files. The files in this work item are only a subset of the object list; omitted objects such as `rxe_req.c`, `rxe_resp.c`, and `rxe_verbs.c` provide significant runtime paths but are outside this research scope.

## Risks
Removing or misordering object files can create unresolved symbols or missing operation paths. Conditional ODP inclusion must stay aligned with fallback stubs in headers such as `rxe_loc.h`.

## Test/Build Signals
Successful `rdma_rxe` build validates object membership. Enabling and disabling `CONFIG_INFINIBAND_ON_DEMAND_PAGING` should respectively include `rxe_odp.o` or rely on stubbed ODP helpers.
