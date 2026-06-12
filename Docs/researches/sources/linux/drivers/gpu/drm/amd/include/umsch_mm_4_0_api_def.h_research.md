# Research: sources/linux/drivers/gpu/drm/amd/include/umsch_mm_4_0_api_def.h

## Purpose

`umsch_mm_4_0_api_def.h` defines the host/firmware command ABI for the AMD Unified Multimedia Scheduler, version 4.0. Driver code fills fixed-size command frames with these unions, submits them through the scheduler interface, and uses the embedded status/fence fields plus optional log buffers to synchronize with scheduler firmware.

## Important APIs/data structures

- Header guard and packing:
  - `__UMSCH_MM_API_DEF_H__`
  - `#pragma pack(push, 4)` / `#pragma pack(pop)` force 4-byte packing for firmware-visible layouts.
- ABI constants:
  - `UMSCH_API_VERSION = 1`
  - `API_FRAME_SIZE_IN_DWORDS = 64`, making each API frame 256 bytes.
  - `API_NUMBER_OF_COMMAND_MAX = 32`
  - `UMSCH_INSTANCE_DB_OFFSET_MAX = 16`
  - hardware queue/instance limits for VCN and VPE.
- Command taxonomy:
  - `enum UMSCH_API_TYPE` currently exposes scheduler type `1`.
  - `enum UMSCH_API_OPCODE` defines command opcodes from `UMSCH_API_SET_HW_RSRC` through `UMSCH_API_UPDATE_AFFINITY`, plus `UMSCH_API_MAX = 0xFF`.
  - `union UMSCH_API_HEADER` packs `type`, `opcode`, `dwsize`, and reserved bits into one dword.
- Scheduling and resource enums:
  - `UMSCH_AMD_PRIORITY_LEVEL` for idle, normal, focus, realtime.
  - `UMSCH_ENGINE_TYPE` for VCN0, VCN1, combined VCN, and VPE.
  - `VM_HUB_TYPE`, `UMSCH_RESUME_OPTION`, and `UMSCH_RESET_OPTION`.
- Logging types:
  - `UMSCH_MS_LOG_CONTEXT_STATE`, `UMSCH_MS_LOG_OPERATION`.
  - `UMSCH_LOG_ENTRY_HEADER`, `UMSCH_LOG_ENTRY_DATA`, `UMSCH_LOG_BUFFER`, and per-operation payload structs.
- Command unions:
  - `UMSCHAPI__SET_HW_RESOURCES`
  - `UMSCHAPI__SET_SCHEDULING_CONFIG`
  - `UMSCHAPI__ADD_QUEUE`
  - `UMSCHAPI__REMOVE_QUEUE`
  - `UMSCHAPI__PERFORM_YIELD`
  - `UMSCHAPI__SUSPEND`
  - `UMSCHAPI__RESUME`
  - `UMSCHAPI__RESET`
  - `UMSCHAPI__SET_LOGGING_BUFFER`
  - `UMSCHAPI__UPDATE_AFFINITY`
  - `UMSCHAPI__CHANGE_CONTEXT_PRIORITY_LEVEL`
  - `UMSCHAPI__QUERY_UMSCH_STATUS`

Each command union overlays a named payload with `uint32_t max_dwords_in_api[API_FRAME_SIZE_IN_DWORDS]`, enforcing a common ring-buffer frame size. `UMSCHAPI__SET_HW_RESOURCES` has an explicit `static_assert` that it fits in the 64-dword frame.

## Control flow

This header does not contain functions, but it defines the protocol flow used by scheduler clients:

1. Driver selects an `UMSCH_API_OPCODE` and sets a `UMSCH_API_HEADER` with scheduler type, opcode, and dword size.
2. Driver fills a command-specific union payload, including resource masks, queue metadata, context save addresses, doorbells, affinity, priority, or log-buffer addresses.
3. Driver submits exactly one 64-dword frame through the scheduler command path.
4. Firmware processes the frame, writes completion through `UMSCH_API_STATUS` fence fields or command-specific status fields, and may emit entries into `UMSCH_LOG_BUFFER`.
5. Driver reads completion fences or query results such as `umsch_mm_healthy`.

The lifecycle-oriented commands imply higher-level state transitions: set hardware resources, set scheduling policy, add queues, yield/suspend/resume/reset queues or engines, adjust affinity or priority, and query health.

## Dependencies

- Uses fixed-width integer types such as `uint32_t` and `uint64_t`, and `bool`; including translation units must have appropriate kernel type definitions available before or through common AMDGPU includes.
- Uses C bitfields and anonymous structs/unions, so compiler and kernel configuration must support the AMDGPU code style.
- Depends on firmware interpreting the exact packed layout, bit assignments, enum values, and frame size.
- No local include directives appear in the file; it is intentionally a standalone ABI definition under the broader AMDGPU include environment.

## Integration points

- UMSCH MM firmware command rings and scheduler mailbox/ring-buffer parsing.
- AMDGPU media and VPE queue management, including VCN0/VCN1/VCN/VPE engine masks, HQD masks, doorbell offsets, MQD addresses, VM context control, and context save-area array indexes.
- Scheduler policy setup for priority bands, per-process quanta, grace periods, and normal priority yield percentage.
- Logging and diagnostics through `UMSCHAPI__SET_LOGGING_BUFFER` and the log entry structures.
- Hang detection and recovery through `UMSCHAPI__RESET`, `SUSPEND`, `RESUME`, and health query commands.

## Risks

- ABI drift is the primary risk: any field reorder, enum renumbering, packing change, or frame-size change can break firmware compatibility.
- Only `UMSCHAPI__SET_HW_RESOURCES` has a visible `static_assert`; other command unions rely on the shared 64-dword overlay without explicit size checks in this file.
- Bitfields in `UMSCH_API_HEADER`, `UMSCH_AFFINITY`, and resource flags are compiler-layout-sensitive; the 4-byte packing and target compiler assumptions are part of the ABI.
- `bool umsch_mm_healthy` inside a packed firmware command depends on the ABI size of `bool` as compiled by the driver side.
- Address fields are split between raw `uint64_t` GPU addresses and low/high dword patterns elsewhere in AMDGPU; callers must provide firmware-visible GPU addresses, not CPU virtual addresses.
- Doorbell offsets, VMID masks, and engine masks are small numeric contracts where invalid values can misroute work or hang queues.

## Test/build signals

- Build signals:
  - The header must compile under AMDGPU kernel builds with the expected integer and boolean type definitions.
  - `static_assert(sizeof(union UMSCHAPI__SET_HW_RESOURCES) <= 256)` must remain true.
  - Additional compile-time size checks in consumers would be valuable for all command unions.
- Runtime signals:
  - Firmware accepts command frames and advances completion fences at expected values.
  - Queue add/remove/suspend/resume/reset paths work across VCN and VPE engines.
  - Scheduler health query returns sane `umsch_mm_healthy` values.
  - Log buffers wrap and report context/queue state transitions consistently.
- Failure signals:
  - Firmware timeouts, unadvanced fences, malformed logs, or queue hangs after layout changes point to command ABI mismatch.
