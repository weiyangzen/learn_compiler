# Research: sources/linux/include/linux/mlx4/device.h

## Purpose
This is the central public mlx4 device contract. It defines hardware capability flags, port/resource/event enums, shared resource structures, core device state, auxiliary-device wrappers, event queue entries, and a broad set of mlx4 core service APIs.

## Important APIs/Data Structures
Major structures include `mlx4_caps`, `mlx4_phys_caps`, `mlx4_buf`, `mlx4_mtt`, `mlx4_db`, `mlx4_hwq_resources`, `mlx4_mr`, `mlx4_mw`, `mlx4_uar`, `mlx4_bf`, `mlx4_cq`, `mlx4_qp`, `mlx4_srq`, address-vector types, counters, quotas, persistent state, `mlx4_dev`, `mlx4_adev`, EQEs, MAD IFC mailboxes, flow-steering specs, and active-port bitmaps. APIs cover resource allocation, MTT/MR/MW, doorbell pages, CQ/QP/SRQ allocation, ports, multicast/unicast, VLAN/MAC, flow steering, EQs, counters, GUIDs, PKeys, clocks, and SR-IOV port mapping.

## Control Flow
Core driver discovery fills capabilities, allocates shared resources, initializes ports, exposes auxiliary devices, and dispatches events. Protocol drivers allocate CQs/QPs/SRQs/MRs through these APIs, attach steering rules, handle EQ events, and release resources by matching free calls.

## Dependencies
It includes auxiliary bus, Ethernet, PCI, completion, radix tree, CPU rmap, crash dump, refcount, and timecounter support.

## Integration Points
The header is the shared ABI between mlx4 core, mlx4_en, mlx4_ib, SR-IOV management, devlink/crashdump support, flow steering, and low-level firmware command code.

## Risks
The file exposes many hardware layout and capability assumptions. Incorrect capability interpretation, port numbering, resource refcounts, endian handling, or SR-IOV slave mapping can break multiple protocol drivers.

## Test/Build Signals
Signals include successful mlx4 core probe, auxiliary protocol driver binding, resource alloc/free stress, port up/down events, flow steering, SR-IOV VF operations, CQ/QP/SRQ events, and clean reset/catastrophic-error recovery.
