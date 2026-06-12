# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.h

## Purpose

`amdgpu_umsch_mm.h` declares the shared state, command inputs, function-table contract, and helper macros for AMDGPU's multimedia user-mode scheduler block, UMSCH MM. It is the interface between common IP lifecycle code, version-specific UMSCH implementations, PSP firmware loading, multimedia queue management, and debug logging.

## Important APIs/Data Structures

- `enum UMSCH_SWIP_ENGINE_TYPE` identifies scheduler-controlled multimedia engines: VCN0, VCN1, combined VCN, and VPE.
- `enum UMSCH_CONTEXT_PRIORITY_LEVEL` defines idle, normal, focus, and realtime scheduler priority levels.
- `struct umsch_mm_set_resource_input` describes VMID masks, engine masks, collaboration masks, logging VMID, and scheduler feature flags.
- `struct amdgpu_umsch_fwlog` is the firmware-log circular-buffer header.
- `struct umsch_mm_add_queue_input` carries process, VM, quantum, CSA, doorbell, engine, MQD, context, queue, priority, and collaboration fields for adding a queue.
- `struct umsch_mm_remove_queue_input` carries doorbell and CSA information for queue removal.
- `struct MQD_INFO` stores ring-buffer base, size, pointers, unmapped state, and VMID.
- `struct umsch_mm_funcs` is the version-specific operation table for resource programming, queue add/remove, register setup, microcode load, and ring lifecycle.
- `struct amdgpu_umsch_mm` is the per-device scheduler state: ring, firmware blob and staged BOs, command buffer, writeback index, scheduler context address, masks, doorbell indexes, hidden mutex, and debug-log BO.

## Control Flow

Common code calls function-table macros such as `umsch_mm_set_hw_resources()`, `umsch_mm_add_queue()`, `umsch_mm_load_microcode()`, and `umsch_mm_ring_start()` after version-specific code installs `struct umsch_mm_funcs`. These macros tolerate missing optional hooks by returning success. Direct register writes use `WREG32_SOC15_UMSCH()`, which either appends register writes to the PSP command buffer when PSP loading is active or writes registers immediately otherwise. Callers serialize hidden scheduler operations with `amdgpu_umsch_mm_lock()` and `amdgpu_umsch_mm_unlock()`.

## Dependencies

- AMDGPU ring, BO, firmware, doorbell, writeback, and IP block types are referenced through broader AMDGPU headers included by users.
- UMSCH firmware header layouts come from `amdgpu_ucode.h`.
- Version-specific implementations, notably UMSCH MM v4.0, provide concrete `umsch_mm_funcs`.
- Debugfs support consumes `struct amdgpu_umsch_fwlog` and log-buffer fields when enabled.

## Integration Points

- `amdgpu_umsch_mm.c` implements the public helpers declared here and exports `umsch_mm_v4_0_ip_block`.
- Multimedia queue creation/removal paths pass `umsch_mm_add_queue_input` and `umsch_mm_remove_queue_input` to version-specific firmware packet emitters.
- PSP loading uses the command-buffer fields and `WREG32_SOC15_UMSCH()` command recording.
- VCN/VPE scheduling policy uses VMID, engine, HQD, AGDB, and priority fields in `struct amdgpu_umsch_mm`.
- Firmware log debugfs readers interpret the log header exactly as declared here.

## Risks

- `struct amdgpu_umsch_mm` begins with `struct amdgpu_ring`; ring callbacks cast ring pointers to scheduler state, so field order is semantically important.
- Function-table macros hide missing hooks by returning zero. That is convenient for optional operations but can mask unsupported mandatory behavior if version setup is incomplete.
- Queue input structs are firmware ABI-like contracts. Field order, size, and bitfields must match scheduler firmware expectations.
- `WREG32_SOC15_UMSCH()` assumes an `adev` identifier is in scope and that command-buffer space is available when PSP loading is active.
- Doorbell indexes and masks are hardware-specific; incorrect AGDB/HQD setup can route queues to the wrong engine or priority.

## Test/Build Signals

- Build signal: version-specific UMSCH files must initialize `struct umsch_mm_funcs` matching this header.
- Runtime signal: adding and removing VCN/VPE queues should produce expected firmware packets and update scheduler state without ring timeouts.
- PSP signal: command-buffer register writes should be consumed successfully by `psp_execute_ip_fw_load()`.
- Debug signal: firmware log buffer header values should remain within `AMDGPU_UMSCHFW_LOG_SIZE`.
