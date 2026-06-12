# Research: sources/linux/drivers/scsi/bnx2i/bnx2i_init.c

## Purpose
Provides bnx2i module initialization, adapter registration with CNIC, adapter lifecycle callbacks, module parameters, global adapter list management, statistics export, and per-CPU completion-thread hotplug setup.

## Important APIs/Data Structures
Exports module parameters `event_coal_min`, `event_coal_div`, `en_tcp_dack`, `error_mask1`, `error_mask2`, `sq_size`, and `rq_size`, plus global `iscsi_error_mask` and per-CPU `bnx2i_percpu`. Important functions are `bnx2i_identify_device`, `get_adapter_list_head`, `bnx2i_find_hba_for_cnic`, `bnx2i_start`, `bnx2i_stop`, `bnx2i_ulp_init`, `bnx2i_ulp_exit`, `bnx2i_get_stats`, `bnx2i_cpu_online`, `bnx2i_cpu_offline`, `bnx2i_mod_init`, and `bnx2i_mod_exit`. Shared state is held in `adapter_list`, `adapter_count`, and `bnx2i_dev_lock`.

## Control Flow
`bnx2i_mod_init` logs the version, normalizes `sq_size`, registers the libiscsi transport, registers the CNIC ULP driver, initializes per-CPU work lists, and installs CPU hotplug callbacks that create one completion thread per online CPU. CNIC device discovery calls `bnx2i_ulp_init`, which allocates an HBA and calls `bnx2i_init_one` to register it with CNIC and add it to the global adapter list. CNIC start sends the firmware iSCSI init message and waits for the hardware interface completion path to set adapter up or init failed. CNIC stop drops sessions, waits for offload/destroy lists and active connections to drain, force-cleans chip endpoints if necessary, and clears adapter state.

Module exit removes HBAs from the global list, unregisters each CNIC device, frees HBA resources, removes CPU hotplug state, unregisters the iSCSI transport, and unregisters from CNIC. CPU-offline handling drains queued work synchronously before stopping the worker.

## Dependencies
Depends on `bnx2i.h`, libiscsi transport registration, CNIC ULP registration, CNIC device callbacks, iSCSI session iteration, PCI/netdev metadata, CPU hotplug APIs, kthreads, per-CPU storage, wait queues, module parameters, mutex/list primitives, and statistics structures shared with CNIC.

## Integration Points
This file supplies lifecycle callbacks referenced in `bnx2i_cnic_cb` from `bnx2i_hwi.c`. It calls allocation, free, session-drop, hardware-disconnect, firmware-init, and completion-processing helpers declared in `bnx2i.h` and implemented in other bnx2i objects. Kconfig and the Makefile include it in the composite `bnx2i` driver, and module metadata exposes the driver version and supported adapter family.

## Risks
Shutdown ordering is subtle: sessions must be dropped, offload/destroy work must drain, active endpoints may need forced chip cleanup, and CNIC registration must be cleared under the global lock. Adapter-list access is serialized by `bnx2i_dev_lock`; missed locking can race with CNIC hotplug. CPU hotplug drains work while disabling new queueing, so completion paths must tolerate missing workers and fallback processing. Firmware init success is asynchronous, so `bnx2i_start` depends on timely KCQE processing.

## Test/Build Signals
Build with `CONFIG_SCSI_BNX2_ISCSI` enabled and CNIC/libiscsi available. Runtime signals include module load/unload, iSCSI transport registration failure unwind, CNIC registration and duplicate/error paths, firmware init success and license/init-failed handling, netdev stop with active sessions, forced cleanup when the daemon is absent, stats retrieval through `bnx2i_get_stats`, and CPU online/offline while SCSI completions are queued.
