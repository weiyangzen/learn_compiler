# Research: sources/linux/drivers/gpu/drm/amd/include/mes_v11_api_def.h

## Purpose
This header defines the MES v11 scheduler firmware API packets exchanged between the driver and Micro Engine Scheduler firmware. It specifies command frame sizing, opcodes, packed packet layouts, logging formats, queue descriptors, scheduling configuration, reset/suspend/resume commands, debug VMID operations, misc operations, and status reporting.

## Important APIs/Data Structures
The ABI starts with `MES_API_VERSION 1`, `API_FRAME_SIZE_IN_DWORDS = 64`, and `#pragma pack(push, 4)`. `union MES_API_HEADER` encodes API type, opcode, and dword size. Core enums cover scheduler opcodes, priority levels, queue types, VM hub types, debug VMID operations, and log operations/states. Important packet unions include `MESAPI_SET_HW_RESOURCES`, `MESAPI_SET_HW_RESOURCES_1`, `MESAPI__ADD_QUEUE`, `MESAPI__REMOVE_QUEUE`, `MESAPI__SET_SCHEDULING_CONFIG`, `MESAPI__SUSPEND`, `MESAPI__RESUME`, `MESAPI__RESET`, `MESAPI__SET_LOGGING_BUFFER`, `MESAPI__QUERY_MES_STATUS`, `MESAPI__PROGRAM_GDS`, `MESAPI__SET_DEBUG_VMID`, `MESAPI__MISC`, `MESAPI__UPDATE_ROOT_PAGE_TABLE`, and `MESAPI_AMD_LOG`.

## Control Flow
The driver builds one fixed-size command frame, fills `MES_API_HEADER` with scheduler type and opcode, populates the matching packet union, and submits it to MES firmware. Completion is represented by `struct MES_API_STATUS` fence address/value fields. Queue lifecycle flow is set hardware resources, configure scheduling, add queues, optionally change priority/yield/suspend/resume, remove queues, and reset or query as needed.

## Dependencies
The file is self-contained aside from standard integer and boolean types expected from its includer. It uses packed layouts and fixed-size arrays so the C representation matches the firmware command ABI.

## Integration Points
The definitions integrate with AMDGPU MES ring submission, hardware-resource setup, queue creation/removal, gang scheduling, debug VMID setup, GDS programming, logging-buffer setup, root page-table updates, register read/write/invalidate misc operations, shader debugger setup, and AMD logging.

## Risks
The packet layouts are firmware ABI. Packing, bitfield order, union size, and the 64-dword frame size must remain consistent with MES v11 firmware expectations. Many fields are GPU addresses or doorbell offsets, so incorrect address space, alignment, or lifetime management can cause firmware failures. Because `MES_LOG_BUFFER` uses a one-entry trailing array pattern, buffer sizing must account for the desired number of log entries.

## Test/Build Signals
Compile-time signals include structure size assumptions in users and successful inclusion by MES implementation code. Runtime signals include successful MES firmware initialization, set-hardware-resource completion fences, queue add/remove tests for GFX/compute/SDMA, suspend/resume/reset handling, debug VMID setup, logging-buffer writes, root page-table updates, and misc register/GART operations.
