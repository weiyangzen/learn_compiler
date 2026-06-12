# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_verbs.h

## Purpose
This header declares the usNIC RDMA verbs callbacks implemented by `usnic_ib_verbs.c`.

## Important APIs/Data Structures
It declares callbacks for link layer, device/port/QP/GID query, PD allocation/deallocation, QP/CQ creation and destruction, QP modification, MR registration/deregistration, ucontext allocation/deallocation, and mmap.

## Control Flow
There is no executable flow. The declarations define the function signatures assigned into `usnic_dev_ops`.

## Dependencies
It includes `usnic_ib.h`, which supplies core driver structures and RDMA types through its includes. The prototypes use RDMA core, uverbs, and VM types.

## Integration Points
`usnic_ib_main.c` consumes this header when building the RDMA device ops table. The implementation consumes it to keep prototypes consistent.

## Risks
RDMA core callback signatures are version-sensitive; stale declarations produce build failures or function-pointer mismatches. Any ABI-affecting prototype must stay aligned with userspace verbs expectations.

## Test/Build Signals
Successful compilation of `usnic_ib_main.c` and `usnic_ib_verbs.c` verifies this declaration boundary. Runtime behavior is covered by the verbs implementation report.
