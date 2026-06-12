# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_main.c

## Purpose

`hns_roce_main.c` is the top-level HNS RoCE device lifecycle and RDMA-core registration file. It connects the hardware-specific `hr_dev->hw` operation table to `ib_device_ops`, handles Ethernet/netdev events for RoCE ports, publishes device capabilities and port state, manages user context mmap entries, initializes HEM-backed resource tables, and tears the device down.

## Important APIs/Data Structures

- `hns_roce_init()` / `hns_roce_exit()` are the main probe/remove-style entry points for the common HNS RoCE layer.
- `hns_roce_register_device()` composes the `ib_device` with base ops, hardware ops, optional MR/FRMR/SRQ/XRC/restrack/stat ops, netdev bindings, and notifier registration.
- `hns_roce_dev_ops` maps RDMA core callbacks to HNS implementations such as PD, CQ, QP, AH, MR, mmap, GID, port query, and ucontext handlers.
- Optional operation tables include `hns_roce_dev_hw_stats_ops`, `hns_roce_dev_mr_ops`, `hns_roce_dev_frmr_ops`, `hns_roce_dev_srq_ops`, `hns_roce_dev_xrcd_ops`, and `hns_roce_dev_restrack_ops`.
- `struct hns_user_mmap_entry` wraps `rdma_user_mmap_entry` with a hardware address and `enum hns_roce_mmap_type`.
- `hr_dev->caps` drives published RDMA limits, supported features, HEM table sizes, stat exposure, and optional features such as SRQ, XRC, FRMR, bonding, and hardware counters.
- `hr_dev->dfx_cnt` is an array of `atomic64_t` counters used to record failure paths such as ucontext, mmap, QP, SRQ, and MR errors.

## Control Flow

Initialization starts in `hns_roce_init()`: allocate diagnostic counters, initialize any hardware command queue, read the hardware profile, initialize the common command interface, initialize EQs, optionally switch commands to event mode, initialize HEM tables, set up HCA software tables, call hardware initialization, register with RDMA core, and register debugfs. Each failure label unwinds the exact prior step.

HEM initialization in `hns_roce_init_hem()` allocates hardware-entry-memory tables for MPT, QPC, IRRL, optional TRRL, CQC, optional SRQC, optional SCCC, optional QPC/CQC timers, and optional GMV. The teardown path unwinds in reverse with feature guards.

HCA software setup in `hns_roce_setup_hca()` initializes locks/lists, UAR state, a private UAR, QP/PD/XRCD/MR/CQ/SRQ software tables, and page-directory bookkeeping. `hns_roce_teardown_hca()` currently destroys bitmap/page-directory state.

Registration builds the `ib_device`, attaches netdevs or a bond device, registers the device, programs MTU/MAC state, then installs a netdevice notifier. Netdev events update MACs and dispatch `IB_EVENT_PORT_ACTIVE` or `IB_EVENT_PORT_ERR` when a LAG master's state changes.

User context allocation validates user input, negotiates feature flags, allocates a UAR, inserts a doorbell mmap entry, initializes record-doorbell page tracking if needed, returns ABI data, and reserves a CQ bank id. Deallocation reverses those resources.

`hns_roce_handle_device_err()` walks all tracked QPs, identifies armed CQs with pending SQ/RQ work, and triggers CQ completion callbacks to help drain/error outstanding work after a device error.

## Dependencies

This file depends on RDMA core headers and helpers (`ib_register_device`, `ib_set_device_ops`, `rdma_user_mmap_*`, `ib_query_port`, `ib_dispatch_event`, `ib_get_eth_speed`), Linux netdevice notifier APIs, PCI resources, and HNS headers (`hns_roce_common.h`, `hns_roce_device.h`, `hns_roce_hem.h`, `hns_roce_hw_v2.h`, `hns_roce_bond.h`). Most hardware work is delegated through `hr_dev->hw`, including GID, MAC, profile, EQ, HEM context, counters, and hardware init/exit methods.

## Integration Points

RDMA core calls the registered `ib_device_ops` for all user verbs and kernel verbs. Netdevice integration supplies Ethernet link state, active MTU, MAC address, and bonding behavior. The mmap helpers provide ABI-visible doorbell/DWQE mappings consumed by user-space providers. Debugfs registration is called after successful RDMA registration. Resource-tracker fill operations are wired in unconditionally through `hns_roce_dev_restrack_ops`, while feature-gated ops expose SRQ, XRC, FRMR, MR reregistration, and hardware stats.

## Risks

- Lifecycle ordering is strict: command mode, EQs, HEM tables, HCA tables, hardware init, RDMA registration, and debugfs each have matching cleanup requirements.
- Netdev notifier paths run concurrently with unregister, bonding changes, and port cache updates; incorrect reference handling would expose stale netdevs.
- Ucontext mmap entries rely on ABI-specific pgoff behavior: doorbell mappings must keep exact offset zero for compatibility.
- Feature flags and PCI revision checks gate user ABI fields; mismatches between kernel and userspace providers can cause invalid mmap, doorbell, or inline-data behavior.
- The local source snapshot shows duplicated function signatures around `hns_roce_query_device()` and `hns_roce_mmap()`, which is a direct compile risk if present in the actual translation unit.

## Test/Build Signals

Build coverage should include this file with `CONFIG_INFINIBAND_HNS` and feature combinations for SRQ, XRC, FRMR, bonding, and HIP08/HIP09 revision paths. Runtime signals include successful `ib_register_device()`, visible `hns_*` or `hns_bond_*` RDMA devices, valid `ibv_devinfo` capability output, functional ucontext mmap, netdev link-change RDMA events, and no DFX counter increments during normal create/query/destroy flows. A syntax-only build would quickly catch the duplicated-signature issue noted above.
