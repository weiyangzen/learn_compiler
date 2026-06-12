# Research: sources/linux/arch/powerpc/platforms/pseries/vas.c

## Purpose
Implements the pSeries backend for PowerPC VAS user windows, specifically NX GZIP copy/paste support under PowerVM. The file owns hypervisor capability discovery, window open/modify/close flows, fault IRQ handling, credit accounting, DLPAR reconfiguration, and suspend/resume migration handling.

## Important APIs/Data Structures
`struct pseries_vas_window` extends generic `struct vas_window` with HV window ID, paste address, IRQs, PID, domain IDs, and fault bookkeeping. `struct vas_caps` and embedded `struct vas_cop_feat_caps` track per-feature capabilities, open-window lists, credit counters, and migration/DLPAR state. Exported entry points are `h_query_vas_capabilities()`, `vas_register_api_pseries()`, `vas_unregister_api_pseries()`, `vas_reconfig_capabilties()`, `pseries_vas_dlpar_cpu()`, and `vas_migration_handler()`. Core internal helpers wrap HCALLs: `h_allocate_vas_window()`, `h_modify_vas_window()`, `h_deallocate_vas_window()`, and `h_get_nx_fault()`.

## Control Flow
Initialization starts in `pseries_vas_init()`: verify radix MMU mode, query overall HV capabilities, initialize sysfs, then fetch QoS/default feature capabilities and register an OF reconfiguration notifier when applicable. User-visible operation comes through `vops_pseries`: `vas_allocate_window()` picks a feature type from flags, reserves a credit, optionally queries home-node associativity, allocates the HV window plus per-window threaded IRQ, modifies the window with PID/flags, acquires the task/mm reference, and links the window into the feature list unless migration or closed-credit state blocks it. Fault delivery is split between `pseries_vas_irq_handler()` and `pseries_vas_fault_thread_fn()` so pending fault counts are preserved while threaded handling repeatedly calls `H_GET_NX_FAULT` and updates CSB state. Close paths call `vas_deallocate_window()`, which either deallocates in HV or only removes already-closed windows from bookkeeping. Reconfiguration paths use `reconfig_close_windows()` and `reconfig_open_windows()` to close/reopen windows after CPU DLPAR or migration suspend/resume events.

## Dependencies
Depends on PowerVM HCALL wrappers (`plpar_hcall*`), PAPR status codes, `asm/vas.h` generic VAS structures, VPHN/home-node associativity calls, Linux IRQ/domain APIs, MM/VMA helpers for zap/remap coordination, and sysfs helpers declared in the local header. It also relies on generic VAS helpers such as `vas_register_coproc_api()`, `get_vas_user_win_ref()`, `vas_update_csb()`, and mm-context tracking.

## Integration Points
Registers as the pSeries VAS implementation via `vas_register_api_pseries()`, exposing `open_win`, `paste_addr`, and `close_win` callbacks to generic VAS user APIs. Hooks into CPU DLPAR through `pseries_vas_dlpar_cpu()` and the OF notifier, and into migration/LPM through `vas_migration_handler()`. Sysfs capability publication is delegated to `sysfs_pseries_vas_init()` and `sysfs_add_vas_caps()`.

## Risks
The code is heavily stateful: credit counters, `nr_open_wins_progress`, and window status bits must remain synchronized across HCALL failures, IRQ teardown, migration, and DLPAR. The mutex ordering with `mmap_lock`/`mmap_mutex` is delicate and deadlock-prone if changed. Fault delivery intentionally avoids `IRQF_ONESHOT`; changing that would drop HV fault interrupts. Reopen/close logic assumes one credit per window and can misbehave if hypervisor semantics change.

## Test/Build Signals
Built only when pSeries VAS support is enabled through the PowerPC platform configuration. Positive runtime signals are `GZIP feature is available`, successful sysfs capability nodes, working window allocation, and migration/DLPAR log messages. Failure signals include HCALL error prints, IRQ mapping/request failures, credit exhaustion messages, and migration resume failures after capability mismatches.
