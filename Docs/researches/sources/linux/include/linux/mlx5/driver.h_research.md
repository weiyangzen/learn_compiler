# Research: sources/linux/include/linux/mlx5/driver.h

## Purpose
This header is the central public mlx5 core driver interface. It defines firmware command ownership/status constants, register IDs, device and port state enums, core device state containers, command queue structures, health and page allocation state, resource helpers, and exported entry points used by mlx5 consumers across Ethernet, RDMA, eswitch, LAG, MACsec, debugfs, devlink, PCI, and auxiliary-device integration.

## Important APIs/Data Structures
The main data structure is `struct mlx5_core_dev`, which binds the Linux `struct device`, optional `struct pci_dev`, PCI/interface state locks, firmware capabilities, command interface, private driver state, profile, Ethernet resources, optional FPGA/MACsec state, clock/tracing/resource dump pointers, write-combining state, and devlink handle.

`struct mlx5_priv` holds most driver-owned runtime subsystems: IRQ and EQ tables, firmware page accounting, health monitoring, debugfs roots, auxiliary devices, event dispatchers, flow steering, MPFS, eswitch, SR-IOV, LAG, devcom, firmware reset, RoCE, flow counter stats, rate limit table, flow table pool, BFREG state, and optional SF manager state.

The command interface is represented by `struct mlx5_cmd`, `struct mlx5_cmd_work_ent`, `struct mlx5_cmd_msg`, `struct mlx5_cmd_mailbox`, `struct mlx5_async_ctx`, and `struct mlx5_async_work`. Exported helpers include `mlx5_cmd_exec()`, `mlx5_cmd_exec_polling()`, `mlx5_cmd_exec_cb()`, `mlx5_cmd_do()`, `mlx5_cmd_check()`, `mlx5_cmd_use_events()`, `mlx5_cmd_use_polling()`, and the typed-size macros `mlx5_cmd_exec_inout()` and `mlx5_cmd_exec_in()`.

Resource and memory data structures include `struct mlx5_core_rsc_common`, `struct mlx5_frag_buf`, `struct mlx5_frag_buf_ctrl`, `struct mlx5_db`, `struct mlx5_uars_page`, `struct mlx5_sq_bfreg`, protection-domain and mkey APIs, PSV/signature context, reserved GID tracking, rate-limit entries, and SW ICM allocation helpers. Inline helpers cover firmware revision reads, mkey index/variant conversions, fragment-buffer indexing, native port/device index derivation, RoCE state, MACsec capability predicates, and PF/VF/ECPF/multi-port classification.

## Control Flow
Device bring-up flows populate `struct mlx5_core_dev`, initialize `struct mlx5_priv`, start page allocation, health polling, command processing, EQ/IRQ tables, debugfs, and optional subsystems. Command callers build firmware input/output buffers, pass them through the command APIs, and receive synchronous completion, polling completion, or asynchronous callback delivery depending on mode.

Event flow is split between fast atomic notifier chains and blocking notifier chains. `mlx5_eq_notifier_register()` wires firmware EQ events into core dispatchers, while `mlx5_notifier_register()` and `mlx5_blocking_notifier_register()` expose events to consumers that need either IRQ-context-safe or slow-path notifications. Health flow uses timer/workqueue state to report firmware issues through devlink health reporters.

Memory/resource control flows allocate fragmented buffers, doorbells, UAR pages, BFREGs, PDs, mkeys, rate-limit entries, and firmware pages through paired create/destroy or get/put APIs. Inline feature predicates gate optional paths such as RoCE, MACsec, PCIe TPH steering tags, SFs, ECPF eswitch management, and write combining.

## Dependencies
The header depends on core kernel primitives such as PCI, IRQs, spinlocks, semaphores, completions, mutexes, xarrays, workqueues, mempools, interrupt/notifier APIs, refcounts, auxiliary bus, debugfs dentries, timers, devlink, net devices, and DMA types. It also depends on mlx5 device-format headers through `linux/mlx5/device.h`, doorbells, EQ definitions, and firmware capability/access macros such as `MLX5_CAP_GEN()`, `MLX5_CAP_FLOWTABLE_*()`, `MLX5_ST_SZ_*()`, and register layout names.

## Integration Points
This header is included by mlx5 subsystem consumers that need the core device handle or command/resource APIs. It integrates with `eq.h` through `struct mlx5_nb`, with flow steering through `struct mlx5_flow_table`, `struct mlx5_flow_group`, and `struct mlx5_flow_handle`, with eswitch and LAG through pointers in `struct mlx5_priv`, with MACsec through optional `macsec_fs` and notifier state, with devlink through health reporters and `mlx5_core_net()`, and with PCI/auxiliary devices through `struct mlx5_adev` and PF/VF helpers.

## Risks
The header exposes shared ABI-like internal contracts for many mlx5 subsystems, so structure field changes can break distant call sites. Command queue locking, token allocation, semaphore throttling, and asynchronous callback lifetime require careful synchronization. Feature predicates depend on firmware capability bits; incorrect gating can enable unsupported hardware paths. Optional `#ifdef` sections for MACsec, SF, SF manager, and PCIe TPH must leave disabled builds with safe stubs or absent references. Fragment-buffer math and mkey conversions are low-level and can corrupt DMA access if index, shift, or page assumptions are wrong.

## Test/Build Signals
Useful build signals include compiling mlx5 core with PF/VF, SR-IOV, devlink health, MACsec enabled and disabled, SF enabled and disabled, and PCIe TPH enabled and disabled. Runtime signals include successful firmware command execution in event and polling modes, clean device probe/remove, stable health reporter behavior, balanced page allocation/reclaim counters, correct debugfs registration cleanup, successful mkey/PD/BFREG allocation lifetimes, and correct RoCE/MACsec/LAG capability gating on devices with different firmware capabilities.
