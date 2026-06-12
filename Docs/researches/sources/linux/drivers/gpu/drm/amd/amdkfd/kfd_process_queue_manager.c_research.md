# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c

## Purpose
This file implements the per-process queue manager. It assigns queue IDs, creates and destroys user queues, updates queue properties and MQDs, manages GWS assignment, coordinates process dequeue on device termination, exposes queue snapshots/wave state, and implements CRIU queue checkpoint/restore.

## Important APIs/Data Structures
- `pqm_init()` and `pqm_uninit()` initialize and destroy `struct process_queue_manager`.
- `pqm_create_queue()` creates compute and SDMA user queues, registers the process with DQM on first queue, allocates MES process/gang context memory when needed, and returns doorbell offsets to user mode.
- `pqm_destroy_queue()` tears down queues, unregisters processes when the last queue is gone, releases BO references, and cleans GWS/MES resources.
- `pqm_update_queue_properties()` and `pqm_update_mqd()` apply ring/priority/PM4 target and MQD-specific updates.
- `pqm_set_gws()` assigns or removes global wave sync resources.
- `kfd_process_get_queue_info()`, `kfd_criu_checkpoint_queues()`, `kfd_criu_restore_queue()`, and `pqm_get_queue_checkpoint_info()` implement queue CRIU metadata and MQD data movement.
- Debugfs `pqm_debugfs_mqds()` dumps queue MQDs.

## Control Flow
Queue creation first finds or reserves a queue ID, checks queue-count limits, registers the process with DQM if this is the first queue, allocates MES process context if necessary, allocates a `process_queue_node`, initializes a `struct queue`, and calls `dev->dqm->ops.create_queue()`. On success it links the queue into `pqm->queues`, adds procfs/sysfs queue visibility, and computes a relative doorbell offset for user mode. Error paths clear the queue-slot bitmap and unregister the process if no queues remain.

Destroying a queue locates the node, unrefs BO-VA queue references, asks DQM to destroy the queue, removes procfs entries, releases buffers/GWS/MES resources, frees the queue node, clears the queue ID bit, and unregisters the process if it became empty. Updates validate queue existence and, for ring changes, acquire a new ring BO before replacing the old one. MQD updates enforce debugger CU-mask restrictions and WGP pairwise CU masks on GFX10+.

CRIU checkpoint iterates PDD queue lists, computes MQD/control-stack sizes, serializes `kfd_criu_queue_priv_data`, copies MQD data through DQM checkpoint callbacks, and writes it to user memory. Restore reads the private data, reconstructs `queue_properties`, finds the target PDD by checkpointed GPU ID, calls `pqm_create_queue()` with restore MQD/control-stack blobs, and reapplies GWS.

## Dependencies
The file depends on `kfd_device_queue_manager.h`, `kfd_kernel_queue.h`, `kfd_priv.h`, AMDGPU KFD memory helpers, and reset-domain synchronization. It calls DQM operations for process registration, queue create/destroy/update, wave state, MQD checkpointing, and process termination.

## Integration Points
Process lifetime in `kfd_process.c` initializes/uninitializes PQM and calls dequeue helpers. Queue buffer validation is delegated to `kfd_queue.c`. DQM and MQD managers perform hardware programming behind the PQM APIs. CRIU ioctl code uses queue info/checkpoint/restore entry points. Debugfs and procfs/sysfs use queue lists and object metadata maintained here.

## Risks
Queue lifetime spans multiple ownership systems: PQM list, qpd DQM lists, BO references, GWS memory, MES context BOs, procfs kobjects, and queue-slot bitmap. Error paths must unwind all partially initialized pieces. `pqm_uninit()` assumes queues are already dequeued and directly releases resources. Restore trusts user-supplied private data after outer capability checks. Doorbell offset calculation depends on process doorbell allocation. GWS behavior differs for MES and specific GC versions. Ring-update validation only replaces the ring buffer, not all queue buffers.

## Test/Build Signals
Runtime signals include creating/destroying compute, SDMA, SDMA_XGMI, and SDMA_BY_ENG_ID queues; hitting max queue limits; first/last queue process registration; MES-enabled context allocation; GWS assignment/removal; CU mask updates; queue property updates with valid and invalid ring mappings; CRIU checkpoint/restore; and debugfs MQD dumps. Fault-injection for allocation and DQM create/destroy failures is especially useful.
