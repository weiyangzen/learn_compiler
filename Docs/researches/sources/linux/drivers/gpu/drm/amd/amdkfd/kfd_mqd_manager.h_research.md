# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.h

## Purpose
This header defines the MQD manager abstraction used by KFD queue management. It describes the operation table for allocating, initializing, loading, updating, destroying, freeing, checkpointing, restoring, debugging, and inspecting MQDs across ASIC generations and queue types.

## Important APIs/Data Structures
The central data structure is `struct mqd_manager`, which contains function pointers for MQD lifecycle and hardware HQD operations, optional wave-state/checkpoint/restore/debugfs hooks, `check_preemption_failed`, `mqd_stride`, an owning `kfd_node`, mutex, and MQD size. `struct mqd_user_context_save_area_header` describes control-stack and wave-state offsets/sizes for newer user context save areas. The header declares common helper APIs implemented in `kfd_mqd_manager.c`, including CU-mask mapping, HIQ/SDMA allocation, CP/SDMA load/destroy/free/is-occupied wrappers, XCC MQD selection, stride calculation, and HIQ preemption failure checks.

## Control Flow
The header itself has no executable flow. It establishes that ASIC-specific initializers fill a `struct mqd_manager` per `KFD_MQD_TYPE`, and DQM calls the function pointers according to queue lifecycle: allocate, init or restore, load, update, checkpoint/wave-state query as needed, destroy, and free.

## Dependencies
It includes `kfd_priv.h`, which supplies KFD node, queue properties, preemption type, update info, memory object, and queue-related types. Debugfs support is conditional through `CONFIG_DEBUG_FS`.

## Integration Points
Generation-specific files such as CIK, v9, v10, v11, v12, and v12.1 implement and populate this abstraction. Kernel queues, user queues, HIQ, DIQ, SDMA queues, CRIU checkpoint/restore, debugger wave-state paths, and DQM all interact through this API.

## Risks
The function-pointer contract is broad; missing hooks for a queue type can cause runtime null dereferences if callers assume support. `mqd_size` and `mqd_stride` must agree with allocation and multi-XCC layout. The user context save header format differs from older `kfd_context_save_area_header` usage, so generation-specific code must copy the correct layout to userspace.

## Test/Build Signals
Build coverage should instantiate all MQD manager initializers and compile debugfs and non-debugfs configurations. Runtime validation should cover CP, HIQ, DIQ, and SDMA queue lifecycles, debugger wave-state retrieval, checkpoint/restore, preemption-failure detection, and multi-XCC stride handling.
