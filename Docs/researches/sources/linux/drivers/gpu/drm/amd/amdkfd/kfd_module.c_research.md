# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_module.c

## Purpose
This file provides KFD module-level initialization and shutdown entry points used by the amdgpu/KGD-to-KFD bridge. It validates module parameters, initializes core KFD subsystems, and tears them down in reverse order.

## Important APIs/Data Structures
Internal functions are `kfd_init` and `kfd_exit`. Exported bridge entry points are `kgd2kfd_init` and `kgd2kfd_exit`. The file uses module-global configuration such as `sched_policy`, `max_num_of_queues_per_device`, `KFD_SCHED_POLICY_HWS`, `KFD_SCHED_POLICY_NO_HWS`, and `KFD_MAX_NUM_OF_QUEUES_PER_DEVICE`.

## Control Flow
Initialization first validates scheduler policy bounds and maximum queue count. It then initializes the KFD character device, topology, and process workqueue, with goto-based unwinding on failure. Procfs initialization is best-effort and does not abort KFD startup. Debugfs initialization follows procfs. Shutdown cleans up active processes, destroys the process workqueue, finalizes debugfs and procfs, shuts down topology, and exits the character device.

## Dependencies
The file includes Linux scheduling/device headers, `kfd_priv.h`, and `amdgpu_amdkfd.h`. It depends on KFD subsystem functions for chardev, topology, process workqueue, procfs, debugfs, and process cleanup.

## Integration Points
amdgpu calls `kgd2kfd_init` and `kgd2kfd_exit` through the KGD/KFD integration layer. Successful initialization enables user-visible KFD device nodes and topology reporting. Shutdown coordinates with process cleanup before removing user-facing and diagnostic interfaces.

## Risks
Parameter validation is the first guardrail; bad values disable KFD entirely. Procfs failure is intentionally ignored, so tests must not assume procfs is always present after successful init. Teardown order is important: process cleanup must run before destroying workqueues and device/topology interfaces. The comment contains a typo in "created", but it has no functional impact.

## Test/Build Signals
Build coverage requires all subsystem init/exit declarations. Runtime signals include successful KFD startup with valid parameters, clean failure unwinding for chardev/topology/workqueue failures, debugfs/procfs behavior when available, and clean module/device shutdown without lingering processes or workqueue activity.
