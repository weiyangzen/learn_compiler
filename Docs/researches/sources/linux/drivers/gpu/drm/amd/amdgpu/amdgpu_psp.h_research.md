# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.h

## Purpose

`amdgpu_psp.h` defines the public PSP contract for AMDGPU. It contains PSP constants, firmware/TA descriptors, runtime database structures, command-ring structures, function-table abstractions, context state, convenience dispatch macros, IP block declarations, and exported PSP service prototypes.

## Important APIs/data structures

- Constants define command/fence buffer sizes, TMR size/alignment, firmware name length, mailbox bits, wait flags, runtime DB layout, and VBIOS mailbox commands.
- Enums cover shared memory sizes, TA type ids, bootloader commands, ring types, PSP register programming ids, memory training states/ops, runtime DB entry types, boot config features, and SCPM status.
- `struct psp_funcs` is the ASIC-specific backend interface for microcode init, bootloader loads, ring operations, reset, memory training, firmware update/dump, RAS capability, reload decisions, register programming, and firmware type mapping.
- `struct ta_funcs` abstracts TA initialize/invoke/terminate for debugfs TA plumbing.
- `struct psp_ring`, `struct psp_bin_desc`, `struct ta_mem_context`, `struct ta_context`, and TA-specific context wrappers model firmware binaries, shared buffers, sessions, response status, and per-TA mutexes.
- `struct psp_context` is the central per-device PSP state: device pointer, ring, command buffer, firmware BOs, PSP firmware descriptors, TMR, fence/cmd BOs, autoload/TMR flags, TA firmware and contexts, mutexes, memory training, boot config, firmware update flags, flash staging, and debugfs SPIROM state.
- Dispatch macros such as `psp_ring_create`, `psp_init_microcode`, `psp_bootloader_load_sos`, `psp_mem_training`, `psp_update_spirom`, and `psp_get_fw_type` call through `psp_funcs` with default fallbacks.

## Control flow

Version-specific backend code fills `psp_context.funcs`. Generic PSP code uses the macros and exported prototypes to invoke backend operations without hard-coding register details. The context accumulates firmware descriptors during microcode parsing, allocates BO-backed shared memory during software/hardware init, and records TA session state during load/invoke/unload.

Runtime DB definitions describe data read from reserved VRAM near the top of memory. Memory training definitions guide cold boot and resume training flows. Flash attributes and debugfs state are conditionally compiled when debugfs is enabled.

## Dependencies

- Includes `amdgpu.h`, `psp_gfx_if.h`, `ta_xgmi_if.h`, `ta_ras_if.h`, `ta_rap_if.h`, and `ta_secureDisplay_if.h`.
- Depends on AMDGPU BOs, firmware objects, DRM device state, mutexes, and optional debugfs.
- Uses TA interface unions/structs and PSP GFX command IDs as ABI with PSP firmware.

## Integration points

- Other AMDGPU subsystems include this header to call PSP services for firmware loading, GPU reset, XGMI topology, RAS commands, HDCP/DTM/RAP/Secure Display invokes, RLC autoload, partition changes, register programming, and SQ perfmon configuration.
- AMDGPU device code references exported PSP IP block version descriptors.
- Sysfs firmware flash group is exported as `amdgpu_flash_attr_group`.
- `amdgpu_psp_debugfs_init` and `amdgpu_ta_if_debugfs_init` layer optional debug interfaces over the same context.

## Risks

- Function dispatch macros assume `psp->funcs` is initialized for many operations; early call ordering matters.
- Several macros return success or `-EINVAL` when a backend method is missing; callers need to understand which operations are optional.
- `struct psp_context` has many lifetime-sensitive BO and firmware pointers; cleanup must match allocation order.
- TA shared memory sizes are fixed ABI expectations with PSP firmware and should not be changed casually.
- Runtime DB offsets and cookies are firmware ABI and tied to VRAM layout.

## Test/build signals

- Header changes require broad AMDGPU builds because PSP, RAS, XGMI, display-content protection, firmware, and debugfs code include it.
- Runtime coverage is visible through PSP IP block initialization, firmware load, TA commands, reset, suspend/resume, and flash/debugfs features.
- `CONFIG_DEBUG_FS` changes the presence of `struct spirom_bo` and SPIROM dump plumbing.
