# Research: sources/linux/include/rdma/rdma_vt.h

## Purpose
This header defines the rdmavt software verbs support layer used by drivers such as hfi1/qib. It wraps common IB verbs objects, device state, port state, driver callbacks, memory tables, QP/CQ/accounting state, and registration APIs.

## Important APIs/Data Structures
Core types include `rvt_ibport`, `rvt_driver_params`, `rvt_ucontext`, `rvt_pd`, `rvt_ah`, `rvt_mmap_info`, `rvt_wss`, `rvt_driver_provided`, and `rvt_dev_info`. Helpers convert generic verbs objects to rdmavt wrappers, manage names, retrieve P_Key values, and calculate atomic ring sizing. Public APIs include `rvt_alloc_device`, `rvt_dealloc_device`, `rvt_register_device`, `rvt_unregister_device`, `rvt_check_ah`, `rvt_init_port`, fast MR registration/invalidation, key validation, and multicast lookup.

## Control Flow
A low-level driver fills `rvt_driver_params` and `rvt_driver_provided`, initializes ports and P_Key tables, allocates an `rvt_dev_info`, then registers it with rdmavt/IB core. Common rdmavt code implements reusable verbs behavior and calls driver-provided hooks for send scheduling, WQE setup, QP private state, port state, MTU conversion, AH validation, mmap, and optional notifications.

## Dependencies
It depends on Linux spinlocks, lists, hash support, PCI, timers, per-cpu counters, and RDMA headers for verbs, MADs, and rdmavt memory regions.

## Integration Points
`rvt_dev_info` embeds `struct ib_device` as its first member, making it the bridge to IB core. Driver callbacks integrate hardware-specific packet scheduling and port behavior. `rdmavt_mr.h` supplies memory-region tables and SG state, while `rdmavt_cq.h` supplies CQ objects.

## Risks
The split between common rdmavt code and driver hooks is delicate. Missing required callbacks, wrong QPN/PSN parameters, stale P_Key tables, or bad port indexes can break common verbs behavior. Several counters are informational and not strictly synchronized, so diagnostic consumers must not treat them as exact.

## Test/Build Signals
Signals include hfi1/qib or other rdmavt provider builds, rvt device registration, port initialization, AH validation, QP allocation/modification/reset, send scheduling callbacks, mmap paths, P_Key lookup, MR key validation, multicast lookup, and trap timer behavior.
