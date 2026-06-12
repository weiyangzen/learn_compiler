# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_device.h

## Purpose
This is the central HNS RoCE driver contract. It defines device constants, capability flags, core resource structures, hardware callback operations, inline conversion helpers, and prototypes shared across the HNS RoCE implementation.

## Important APIs/Data Structures
- Capability and size constants cover PCI revisions, CQE/EQE/QPC sizes, page sizes, bank masks, resource limits, and feature flags such as SRQ, XRC, bonding, record doorbells, direct WQE, and atomics.
- Resource structures include `hns_roce_ucontext`, PD, XRCD, MR/MTR/HEM, WQ, DB, CQ, SRQ, QP, EQ, and per-resource tables.
- `struct hns_roce_caps` captures firmware/hardware limits, table dimensions, hop numbers, page sizes, counters, and defaults.
- `struct hns_roce_hw` is the hardware-specific operation table for init/exit, mailbox posting, GID/MAC programming, context encoding/query, HEM programming, QP modification, EQ setup, counters, DSCP mapping, and device ops.
- `struct hns_roce_dev` embeds `ib_device`, PCI/device pointers, MMIO bases, capabilities, command queue, resource tables, EQs, debugfs state, and DFX counters.
- Inline helpers convert RDMA core objects to HNS containers and compute buffer/page/HEM values.

## Control Flow
The header does not implement full resource flows, but it defines how flows connect: RDMA core objects embed HNS-specific state, hardware-independent code calls function pointers in `hns_roce_hw`, and resource modules call the declared lifecycle APIs. Inline helpers support fast lookup, DMA address calculation, traffic-class extraction, netdev lookup, and hardware page conversions.

## Dependencies
It depends on Linux PCI APIs, RDMA verbs, the HNS userspace ABI header, and local debugfs definitions. Many declarations reference kernel primitives such as xarrays, IDAs, mutexes, spinlocks, completions, workqueues, DMA addresses, MMIO pointers, and netdevs.

## Integration Points
Every HNS RoCE module in this work item includes or depends on this header. It is the bridge between RDMA core (`ib_device`, `ib_cq`, `ib_qp`, `ib_mr`), HNS hardware callbacks, command handling, HEM/MTR memory translation, doorbells, event queues, debugfs, and bonding.

## Risks
This header has high blast radius: ABI structure changes, field reordering, or constants must remain synchronized with hardware-specific code and userspace ABI expectations. Capability flags gate cleanup and creation paths; stale flags can enable unsupported features or skip needed teardown. Inline helpers assume valid embedded object layouts and initialized device pointers.

## Test/Build Signals
Build signals are broad because nearly every HNS RoCE object depends on this header. Runtime validation comes from device probe, RDMA object lifecycle tests, userspace uverbs compatibility, reset handling, debugfs counter access, and feature-specific tests for SRQ/XRC/CQ/DB/HEM/bond paths.
