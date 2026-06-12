# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c

## Purpose

This file implements the KFD device queue manager. It owns queue creation, destruction, update, eviction, restoration, runlist programming, VMID and doorbell assignment, SDMA queue allocation, MES integration, HWS packet-manager operation, non-HWS direct HQD loading, per-queue reset handling, debug queue support, CRIU checkpoint helpers, and debugfs dumps.

## Important APIs/Data Structures

- `device_queue_manager_init` selects scheduler operations and ASIC callbacks, initializes MQD managers, allocates HIQ/SDMA MQD trunk memory for packet-manager mode, and calls the selected `initialize` operation.
- `device_queue_manager_uninit` stops the scheduler, releases DQM state, and frees the manager.
- `struct device_queue_manager` holds public `ops`, ASIC-specific `asic_ops`, MQD managers, packet manager, queue/process lists, counters, VMID mapping, SDMA bitmaps, scheduler state, fence memory, and hang-detection buffers.
- Main queue operations are `create_queue_nocpsch`, `create_queue_cpsch`, `destroy_queue_nocpsch`, `destroy_queue_cpsch`, `update_queue`, `evict_process_queues_*`, and `restore_process_queues_*`.
- HWS/MES control is centered on `execute_queues_cpsch`, `unmap_queues_cpsch`, `map_queues_cpsch`, `add_queue_mes`, `remove_queue_mes`, `halt_cpsch`, and `unhalt_cpsch`.

## Control Flow

- Initialization chooses no-HWS for Hawaii and Tonga, otherwise follows the module scheduling policy. HWS policies use CPSCH operations; no-HWS uses direct MQD load/destroy operations.
- ASIC callback tables are selected by ASIC family or GC IP version, then `init_mqd_managers` builds MQD managers for all `KFD_MQD_TYPE_*` values.
- Queue creation reserves SDMA resources when needed, allocates a doorbell ID, initializes or restores an MQD, links the queue into the QPD list, updates active counters, and either loads the MQD directly, sends an HWS runlist, or adds the queue to MES.
- Queue updates unmap or remove active queues first, mutate the MQD through the MQD manager, reconcile active/GWS counters, then remap through HWS/MES or direct load.
- Eviction marks all QPD queues evicted and inactive; restore updates page table base, clears eviction state, and reloads or remaps queues.
- HWS unmap sends packet-manager commands, waits on a GTT fence, checks preemption failure indicators, attempts per-queue compute or SDMA reset, and escalates to GPU reset on unrecoverable hangs.

## Dependencies

- Depends on `kfd_device_queue_manager.h`, `kfd_mqd_manager.h`, `kfd_kernel_queue.h`, packet manager APIs, KFD process/QPD/queue structures, and debug helpers.
- amdgpu dependencies include reset-domain semaphores, MES add/remove/suspend/resume functions, SDMA reset, queue mask conversion, GPU reset, VM page directory lookup, and HDP flush.
- ASIC operations supplied by generation-specific files provide `update_qpd`, `set_cache_memory_policy`, `init_sdma_vm`, and MQD manager construction.
- Uses Linux bitmap, mutex, waitqueue, workqueue, userspace copy, scheduler, ratelimit, and debugfs/seq_file facilities.

## Integration Points

- Process queue manager and chardev paths call DQM `ops` when userspace creates, updates, destroys, suspends, resumes, checkpoints, or restores queues.
- `kfd_device.c` starts and stops the DQM during device init, suspend, resume, reset, and debugfs HWS hang injection.
- Doorbell allocation here relies on process doorbell backing allocated by `kfd_doorbell.c`.
- Events are raised for queue deletion and reset/hang conditions through KFD debug and event signaling paths.
- MES mode bypasses packet-manager runlist submission and directly calls amdgpu MES hardware queue APIs, while still using KFD queue accounting.

## Risks

- Locking is delicate. `dqm_lock` disables reclaim while held, and several paths deliberately drop it before MQD allocation/free or wait operations to avoid circular locks.
- Active queue counters, total queue counters, GWS counters, and per-QPD queue counts must remain consistent across creation failure unwinds, update transitions, eviction, restore, and process termination.
- HWS fence timeouts and preemption failure checks can escalate to per-queue reset or full GPU reset; false positives or missed failures affect all processes on the device.
- Doorbell restore IDs and SDMA restore IDs are validated for CRIU. Incorrect acceptance can map restored queues onto resources already in use.
- MES paths return success without programming when scheduling is stopped or halted, so callers must account for deferred hardware state.

## Test/Build Signals

- Build signals include successful compilation with all generation-specific DQM and MQD manager variants and with MES API structures available.
- Queue create/update/destroy tests should cover compute, SDMA, SDMA_XGMI, SDMA_BY_ENG_ID, inactive queues, GWS queues, debug queues, and CRIU restore IDs.
- Suspend/resume and eviction tests should verify queue ID arrays returned to userspace, event status clearing, context-save copy work, and active counter restoration.
- HWS tests should observe packet-manager runlist submission, fence completion, queue reset signaling, and debugfs HQD dumps.
- MES tests should validate `add_hw_queue`, `remove_hw_queue`, bad queue suspension, all-queue suspend/resume, and GPU reset escalation on MES failures.
