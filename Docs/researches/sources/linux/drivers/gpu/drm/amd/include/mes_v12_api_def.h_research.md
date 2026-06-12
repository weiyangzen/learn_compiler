# Research: sources/linux/drivers/gpu/drm/amd/include/mes_v12_api_def.h

## Purpose
This header defines the MES v12 scheduler firmware API packet contract. It is the v12 successor to the MES v11 API, with a newer version number, wider packing, larger log buffer, extra scheduler commands, explicit error encoding, RRMT-aware register operations, SE-mode control, gang submit control, and TLB invalidation packets.

## Important APIs/Data Structures
The ABI uses `MES_API_VERSION 0x14`, `AMDGPU_MES_LOG_BUFFER_SIZE 0xC000`, fixed 64-dword frames, and `#pragma pack(push, 8)`. `union MES_API_HEADER` remains the command header. Scheduler opcodes include v11 operations plus `SET_SE_MODE`, `SET_GANG_SUBMIT`, and `INV_TLBS`. New error helpers define high-32-bit completion-fence error encoding through `MES_ERR_CODE`. Packet unions cover hardware resources, queue add/remove, scheduling config, yield, priority change, suspend/resume/reset, logging, query subcommands, debug VMID, misc operations, root page-table updates, AMD log, SE mode, gang submit, and TLB invalidation.

## Control Flow
The runtime pattern is fixed-frame command submission to MES firmware. The driver fills a version-specific packet, submits it, and waits for the completion fence described by `MES_API_STATUS`; v12 also documents a completion interrupt/fence error format. Queue flow includes hardware resource setup, scheduling configuration, add/remove, priority updates, suspend/resume, reset/hang detection, and optional gang-submit or SE-mode operations.

## Dependencies
The file is primarily self-contained but depends on standard fixed-width integer and boolean types from its includer. Because it changes packing to 8 bytes and uses flexible array syntax in `MES_LOG_BUFFER`, consumers must compile with compatible C/kernel assumptions.

## Integration Points
Integration points include MES v12 ring submission, firmware initialization, scheduler health queries, process/gang context-array sizing, queue lifecycle management, reset and hang detection, debug VMID setup, shader debugger controls, root page-table updates, register read/write/wait with RRMT steering, logging, SE mode changes, gang submit relationships, and GC/MM hub TLB invalidation.

## Risks
This is a strict firmware ABI: using v11 packing or packet layouts with v12 firmware would corrupt command interpretation. The completion fence can encode errors, so callers must decode high bits rather than treating any fence write as success. Several v12 fields preserve compatibility aliases, such as `gds_size`/`kfd_queue_size`, which need careful use. RRMT fields affect multi-die register targeting, and wrong values can steer register operations to the wrong die. TLB invalidation ranges must be exact to avoid stale mappings or excessive invalidation.

## Test/Build Signals
Build signals include successful compilation of v12 MES users and any structure-size checks. Runtime signals include MES v12 set-hardware-resource completion, queue add/remove across queue types, scheduler status queries, suspend/resume/reset with hang detection, completion-fence error decoding, debug VMID setup, RRMT register operations, SE mode changes, gang submit commands, and targeted or whole-VM TLB invalidation.
