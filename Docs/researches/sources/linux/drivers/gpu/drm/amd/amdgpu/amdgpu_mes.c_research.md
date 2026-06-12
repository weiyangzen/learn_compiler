# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c

## Purpose
`amdgpu_mes.c` implements common Micro Engine Scheduler support. It initializes MES resources, doorbells, writeback slots, event logs, hung-queue buffers, firmware metadata, queue map/unmap/reset commands, register access through MES misc ops, shader debugger commands, suspend/resume-all operations, and debugfs event-log exposure.

## Important APIs/Data Structures
- `amdgpu_mes_init()` and `amdgpu_mes_fini()` allocate/free MES doorbells, writeback slots, event log BOs, hung queue arrays, locks, and ID allocators.
- `amdgpu_mes_init_microcode()` requests MES firmware, extracts start addresses and versions, and registers PSP-loaded ucode records.
- `amdgpu_mes_map_legacy_queue()`, `amdgpu_mes_unmap_legacy_queue()`, and `amdgpu_mes_reset_legacy_queue()` wrap firmware queue-management commands.
- `amdgpu_mes_detect_and_reset_hung_queues()` asks firmware to detect/reset hung queues and returns doorbell IDs.
- `amdgpu_mes_rreg()`, `amdgpu_mes_wreg()`, `amdgpu_mes_reg_write_reg_wait()`, and `amdgpu_mes_hdp_flush()` tunnel register operations through MES.
- `amdgpu_mes_set_shader_debugger()`, `amdgpu_mes_flush_shader_debugger()`, and `amdgpu_mes_update_enforce_isolation()` issue configuration/debugger misc ops.

## Control Flow
Initialization derives HQD masks from graphics, compute, and SDMA topology; reserves VMID masks; allocates per-pipe writeback slots; reserves aggregated doorbells by priority; optionally allocates event logs and hung queue buffers; and unwinds all allocations on failure. Queue operations build input structs from `amdgpu_ring` fields, take the MES lock, call the installed firmware callback, release the lock, and log errors. Firmware init builds a firmware filename from GC IP version and pipe type, supports a fallback filename for some GC 11 scheduler firmware, and updates PSP firmware accounting.

## Dependencies
The file depends on firmware APIs, DRM exec headers, AMDGPU ring/GFX/SDMA/doorbell/writeback/BO/PSP/NBIO/GFX helpers, `amdgpu_mes.h`, `amdgpu_mes_ctx.h`, and SOC15 common definitions. It requires an ASIC-specific `amdgpu_mes_funcs` table.

## Integration Points
MES integrates with legacy queue mapping, user-mode queue scheduling, KFD queue eviction, GPU reset, debugger/trap setup, HDP flush, PSP firmware loading, debugfs, and XCC partitioning. `amdgpu_mes_lock()` from the header is critical for calls that can occur from MMU notifier/reclaim-related paths.

## Risks
Most operations require non-null firmware callbacks; missing `misc_op` returns errors. Lock ordering is sensitive because MES may be used under MMU notifier paths. `amdgpu_mes_rreg()` frees the writeback slot only if `addr_offset` is nonzero, so slot zero would not be freed if allocated. Hung queue logic assumes buffers and offsets are initialized by ASIC code. Firmware naming differs by generation and `enable_uni_mes`.

## Test/Build Signals
Runtime signals include MES mask logs at init, firmware request failures, event log debugfs contents, queue map/unmap/reset errors, hung queue detection results, register operation errors, and suspend/resume-all support by firmware version. Build coverage should include debugfs and multiple GC/MES firmware-generation paths.
