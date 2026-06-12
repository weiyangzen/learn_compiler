# Research: sources/linux/include/rdma/ib_verbs.h

## Purpose
This is the central kernel RDMA verbs interface. It defines the common InfiniBand/RoCE/iWARP object model, capability bits, object attributes, provider operation table, and inline helpers that upper-layer protocols and hardware drivers use to create, modify, post to, poll, and destroy RDMA resources.

## Important APIs/Data Structures
Key objects include `struct ib_device`, `ib_device_ops`, `ib_client`, `ib_pd`, `ib_qp`, `ib_cq`, `ib_srq`, `ib_mr`, `ib_mw`, `ib_ah`, `ib_ucontext`, `ib_uobject`, `ib_wq`, `ib_rwq_ind_table`, `ib_dm`, `ib_dmah`, `ib_flow`, and `ib_counters`. Attribute structures describe device, port, QP, CQ, SRQ, AH, memory, flow steering, hardware stats, and user mmap state. Public APIs include device/client registration, PD/AH/SRQ/QP/CQ/MR/WQ creation and destruction, QP transitions, posting send/recv WRs, CQ polling/notification, DMA mapping helpers, multicast attach/detach, netdev association, GID/P_Key lookup, RoCE GID rescans, sub-device management, and uverbs helper routines.

## Control Flow
Drivers allocate and initialize an `ib_device`, install `ib_device_ops`, then register it so clients can attach. Consumers allocate protection domains, CQs, QPs, memory regions, and address handles; fast-path helpers such as `ib_post_send`, `ib_post_recv`, `ib_poll_cq`, and `ib_req_notify_cq` dispatch directly through provider ops. Control-plane flows use query/modify functions and inline capability checks to select IB, RoCE, OPA, raw packet, or iWARP behavior. User-facing flows pass `ib_udata` or `uverbs_attr_bundle` through the core to driver callbacks.

## Dependencies
The header depends heavily on Linux device, netdevice, DMA, workqueue, XArray, refcount, cgroup, MMU notifier, DIM, and user-copy APIs. It imports RDMA UAPI headers, restrack, counters, signature, FRMR pools, and dma-buf support. Many enums mirror UAPI values, so ABI compatibility depends on keeping those relationships stable.

## Integration Points
`ib_device_ops` is the main hardware-provider integration contract. `ib_client` is the client attachment contract for modules such as RDMA CM and IPoIB. Net namespace and netdev helpers connect RoCE/iWARP devices to Linux networking. Restracker and netlink fill callbacks expose objects to RDMA tooling. Counter callbacks integrate with `rdma_counter`, and iWARP callbacks bridge to `iw_cm`.

## Risks
This file is a high-blast-radius ABI and driver contract: changing struct layout, enum values, capability semantics, object lifetime rules, or inline wrappers can break providers, ULPs, uverbs, or userspace tooling. Risks include reference leaks across AH/GID attributes and mmap entries, QP/CQ lifetime races, mismatched user/kernel object destruction paths, bad DMA behavior when `ib_uses_virt_dma()` differs from real DMA devices, and incorrect protocol capability checks on OPA/RoCE/iWARP ports.

## Test/Build Signals
Build signals are compile coverage across `CONFIG_INFINIBAND`, `CONFIG_INFINIBAND_USER_ACCESS`, `CONFIG_CGROUP_RDMA`, dynamic debug, and provider drivers. Functional signals include RDMA core registration tests, uverbs object creation/destruction, QP state transition tests using `ib_modify_qp_is_ok`, CQ polling/notification, MR registration and invalidation, RoCE GID table updates, RDMA netlink/resource dumps, and provider-specific selftests or kselftests that exercise verbs.
