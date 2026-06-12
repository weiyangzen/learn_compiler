# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.h

## Purpose

This header defines the public interface and core state for KFD's device queue manager. It abstracts queue scheduling across no-HWS, HWS/CPSCH, MES, and ASIC-specific register/MQD behavior while exposing helpers used by process, debug, checkpoint, and device-management code.

## Important APIs/Data Structures

- `struct device_queue_manager_ops` is the main operation table for queue lifecycle, process registration, scheduler lifecycle, halt/unhalt, kernel debug queues, cache policy, termination, eviction/restore, reset, wave-state, and checkpoint operations.
- `struct device_queue_manager_asic_ops` contains generation-specific hooks for QPD setup, cache policy, SDMA VM initialization, and MQD manager construction.
- `struct device_queue_manager` stores operation tables, MQD managers, packet manager, owning `kfd_node`, queue/process lists, locks, counters, SDMA bitmaps, VMID/PASID mappings, scheduler flags, fence memory, and hang detection state.
- `struct device_process_node` links a QPD into the device-wide queue list.
- `union SQ_CMD_BITS` and `union GRBM_GFX_INDEX_BITS` encode register command fields used for wavefront reset/debug control.

## Control Flow

- Device code calls `device_queue_manager_init`, which populates the operation tables declared here and returns a configured `struct device_queue_manager`.
- Process and queue management code invokes `dqm->ops.*` rather than choosing no-HWS, HWS, or MES behavior directly.
- ASIC-specific implementation files populate `device_queue_manager_asic_ops` through `device_queue_manager_init_cik`, `device_queue_manager_init_vi`, `device_queue_manager_init_v9`, `device_queue_manager_init_v10`, `device_queue_manager_init_v11`, `device_queue_manager_init_v12`, and `device_queue_manager_init_v12_1`.
- Inline helpers compute SH_MEM base fields, wrap DQM locking with no-reclaim protection, read SDMA activity counters from userspace queue memory, and refresh IQ wait-time data.

## Dependencies

- Includes Linux list, mutex, rwsem, and `sched/mm` facilities plus KFD private and MQD manager definitions.
- Depends on KFD queue, process, QPD, KFD CRIU, and debug structures defined in included private headers.
- The lock helpers depend on `memalloc_noreclaim_save` and `memalloc_noreclaim_restore` because DQM locks can be taken from MMU notifier contexts.
- Exposed declarations are implemented by the shared DQM file and generation-specific DQM files.

## Integration Points

- `kfd_device.c` owns DQM creation/destruction and scheduler start/stop via this interface.
- Process queue manager, debug, CRIU, and event-related paths call exported helpers such as `suspend_queues`, `resume_queues`, `reserve_debug_trap_vmid`, `set_queue_snapshot_entry`, and `kfd_dqm_is_queue_in_process`.
- Generation-specific files use `get_sh_mem_bases_32`, `get_sh_mem_bases_nybble_64`, and operation table types to program compatible SH_MEM and SDMA state.
- Debugfs code uses `dqm_debugfs_hqds` and `dqm_debugfs_hang_hws` declarations when debugfs is enabled.

## Risks

- Operation table contracts are broad; a missing callback in a scheduler mode or ASIC table can cause runtime null dereferences or unsupported behavior.
- `dqm_lock` must be used consistently around manager state, and callers must respect the no-reclaim lock intent to avoid MMU notifier deadlocks.
- `VMID_NUM` is fixed at 16, so code using `vmid_pasid` must keep hardware VMID ranges within that bound.
- Inline SDMA counter reads access userspace pointers and can fail; users of queue activity accounting must tolerate those failures.
- `device_queue_manager` contains state for multiple modes, so fields such as `packet_mgr`, `sched_halt`, `active_runlist`, and `detect_hang_info` have mode-specific validity.

## Test/Build Signals

- Build signal: every file including this header must see complete declarations for KFD private queue/process types and generation-specific init functions.
- Static analysis should verify every `device_queue_manager_ops` member used by callers is initialized in the relevant scheduler modes.
- Locking tests or lockdep should focus on DQM lock paths involving MMU notifier, process mutex, event mutex, and MQD allocation/free.
- Runtime signal: queue creation, debug suspend/resume, CRIU checkpoint, and debugfs HQD dump all exercise different exported portions of this interface.
