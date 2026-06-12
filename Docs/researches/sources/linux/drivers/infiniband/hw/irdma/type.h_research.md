# Research: sources/linux/drivers/infiniband/hw/irdma/type.h

## Purpose
`type.h` is the main software-context type catalog for the IRDMA hardware layer. It ties together device, VSI, QP, CQ, CEQ, AEQ, CQP, memory-registration, offload, stats, qhash, virtual-channel, work-scheduler, and command-dispatch data structures used by the rest of the driver.

## Important APIs and Data Structures
Important enums include debug categories, page sizes, terminate layers/error types, hardware statistics indices, feature identifiers, scheduling priorities, VF/VM/PF type, HMC profile, qhash entry/manage types, queue types, and reserved CQ/QP ids.

Core runtime structs include `irdma_hw`, `irdma_sc_dev`, `irdma_sc_vsi`, `irdma_sc_qp`, `irdma_sc_cq`, `irdma_sc_cqp`, `irdma_sc_aeq`, `irdma_sc_ceq`, `irdma_sc_srq`, `irdma_sc_pd`, and `irdma_pfpdu`. Configuration and command structs include `irdma_cqp_init_info`, `irdma_device_init_info`, `irdma_vsi_init_info`, `irdma_qp_init_info`, `irdma_qp_host_ctx_info`, `irdma_create_qp_info`, `irdma_modify_qp_info`, `irdma_cq_init_info`, `irdma_modify_cq_info`, `irdma_srq_init_info`, and many CQP operation payloads in `struct cqp_info`.

Offload structs model TCP (`irdma_tcp_offload_info`), iWARP (`irdma_iwarp_offload_info`), UDP (`irdma_udp_offload_info`), and RoCE (`irdma_roce_offload_info`) state. Memory-related structs model STAG allocation, memory-window allocation, non-shared registration, fast registration, deallocation, and shared STAG registration. The file also declares the common hardware-control API prototypes implemented across the driver and the inline `irdma_sc_cqp_get_next_send_wqe` wrapper.

## Control Flow
This header does not implement major control flow, but it defines the object graph that runtime code follows. Device initialization fills `irdma_sc_dev` from `irdma_device_init_info`, creates a CQP from `irdma_cqp_init_info`, initializes VSIs, then creates queues and command objects using the declared init/control APIs. CQP work is represented by `struct cqp_cmds_info`, whose union payload selects the operation-specific input block. QP exception handling flows through `irdma_sc_qp.pfpdu`, which is consumed by `puda.c`.

## Dependencies
`type.h` includes `osdep.h`, `irdma.h`, `user.h`, `hmc.h`, `uda.h`, `ws.h`, and `virtchnl.h`. It depends on Linux list, spinlock, mutex, timer, atomic, DMA, MMIO, and device types. It imports user-kernel queue objects from `user.h`, address-handle types from `uda.h`, HMC/virtual-channel definitions, and work-scheduler types.

## Integration Points
Most files in this IRDMA driver slice use `type.h` as the shared vocabulary. `puda.c` consumes `irdma_sc_dev`, `irdma_sc_vsi`, `irdma_sc_qp`, `irdma_sc_cq`, and `irdma_pfpdu`. `uda.c` consumes `irdma_sc_cqp` and AH/multicast command payloads. `uk.c` implements the lower-level user-kernel queue members embedded here. Broader control paths use the declared `irdma_sc_*` APIs for CCQ/CEQ/AEQ/CQP/QP/CQ/SRQ/HMC/statistics operations.

## Risks
The file is highly coupled: small structural or enum changes can affect descriptor layout, queue setup, command dispatch, and error handling across the driver. Many structs hold hardware indices, physical addresses, MMIO pointers, and bitfield booleans, so initialization order and zeroing discipline matter. `struct cqp_info` is a large union; consumers must match `cqp_cmd` with the correct union arm. The `irdma_sc_dev` object centralizes locks, hardware pointers, feature flags, CQP/CEQ/CQ state, and callbacks, making lifetime and concurrency assumptions important.

## Test/Build Signals
Build signals include all dependent C files compiling after any type or prototype change. Runtime signals include successful device initialization, CQP create/destroy, VSI setup, QP/CQ/SRQ create/modify/destroy, stats gathering, qhash operations, AH/multicast commands, and IEQ partial-FPDU handling. ABI-sensitive queue structures from `user.h` embedded here should be tested against user-space provider expectations.
