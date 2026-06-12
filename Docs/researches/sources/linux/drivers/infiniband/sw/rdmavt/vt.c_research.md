# Research: sources/linux/drivers/infiniband/sw/rdmavt/vt.c

## Purpose
`vt.c` is the RDMAVT module and device-registration core. It allocates/deallocates RDMAVT devices, installs common `ib_device_ops`, validates lower-driver callback support, initializes common subsystems, registers with IB core, and unregisters/cleans up devices.

## Important APIs/Data Structures
Exports include `rvt_alloc_device`, `rvt_dealloc_device`, `rvt_register_device`, `rvt_unregister_device`, and `rvt_init_port`. Static verbs handlers include query/modify device/port, query pkey/gid, user context allocation, and immutable port query. `rvt_dev_ops` maps many RDMA verbs to RDMAVT implementations. `check_support` validates required `rvt_dev_info::driver_f` callbacks per verb.

## Control Flow
Module init initializes CQ global state; module exit cleans it up. Device allocation uses IB core allocation and creates the RDMAVT port pointer array. Registration validates driver support, installs `rvt_dev_ops`, initializes mmap, QP, AH, SRQ, multicast, MR, WSS, CQ and PD counters, sets user verbs capabilities and node type, registers the IB device, and creates MAD agents. Error paths unwind WSS, MR, and QP initialization. Unregistration removes MAD agents, unregisters the IB device, and tears down WSS, MR, and QP state. Port initialization records per-port data and pkey table pointers.

## Dependencies
The file depends on Linux module and DMA infrastructure, RDMA core device registration, RDMAVT subsystem headers for AH/CQ/MR/PD/QP/SRQ/mcast/mmap/MAD, and tracepoints. It also depends on lower-driver callbacks for PCI device access, port state, MTU conversion, send scheduling, QP lifecycle, and optional user-context operations.

## Integration Points
This is the central integration point for lower RDMAVT drivers such as HFI/QIB-style providers. It wires RDMAVT verbs into IB core and delegates hardware-specific behavior to `driver_f`. It also coordinates subsystem initialization order and shared counters.

## Risks
`check_support` is the main guardrail; missing callback validation can produce later NULL calls. Registration unwind must mirror initialization order to avoid leaks. Query helpers intentionally read pkey/gid state without locks, accepting stale reads. Any change in `rvt_dev_ops` affects kernel/user verbs ABI behavior.

## Test/Build Signals
Build signals include module init/link success and exported symbol users. Runtime signals include successful device registration, `ibv_devinfo`-style queries, port/pkey/gid queries, QP/CQ/MR/SRQ verbs, unregister cleanup without leak reports, and trace `rvt_dbg` messages around registration.
