# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.c

## Purpose

`amdgpu_umsch_mm.c` implements the common AMDGPU IP block wrapper for the multimedia user-mode scheduler, UMSCH MM. It handles packet submission on the scheduler ring, fence polling, ring function hooks, firmware request and BO staging, PSP command-buffer execution, software/hardware init and fini, suspend/resume, and debugfs firmware-log exposure.

## Important APIs/Data Structures

- `amdgpu_umsch_mm_submit_pkt()` writes packets into the UMSCH ring and commits them.
- `amdgpu_umsch_mm_query_fence()` waits for the ring sync sequence by polling and reports timeouts.
- `umsch_v4_0_ring_funcs` is the `struct amdgpu_ring_funcs` table for UMSCH MM rings.
- `amdgpu_umsch_mm_ring_init()` configures the ring as schedulerless, doorbell-backed, MMHUB0, and initializes it with a fixed doorbell index.
- `amdgpu_umsch_mm_init_microcode()` requests `amdgpu/umsch_mm_4_0_0.bin` for supported VCN IP versions, parses `umsch_mm_firmware_header_v1_0`, records start addresses and sizes, and registers PSP ucode entries when PSP loading is active.
- `amdgpu_umsch_mm_allocate_ucode_buffer()` and `amdgpu_umsch_mm_allocate_ucode_data_buffer()` copy firmware ucode/data payloads into reserved VRAM BOs.
- `amdgpu_umsch_mm_psp_execute_cmd_buf()` asks PSP to execute a generated register-write command buffer.
- `umsch_mm_*_init/fini/suspend/resume()` form the IP block lifecycle registered through `umsch_mm_v4_0_ip_block`.
- `amdgpu_umsch_fwlog_init()` and debugfs read support expose a circular firmware log buffer.

## Control Flow

Early init selects version-specific function pointers for VCN 4.0.5 and 4.0.6, assigns ring funcs, and programs register offsets through `umsch_mm_set_regs()`. Software init allocates writeback space, a GTT command-buffer BO, a debug-log BO, initializes the hidden mutex and AGDB doorbell indexes, initializes the ring, and requests firmware. Hardware init loads microcode through the version-specific hook, starts the ring, and sends hardware resource configuration. Hardware fini stops the ring and frees staged firmware BOs; software fini releases the firmware blob, ring, mutex, command buffer, debug log, and writeback slot.

Direct packet submission allocates ring space, writes the packet dwords, and commits. Fence query polls the ring's emitted sync sequence with `adev->usec_timeout`. PSP command-buffer execution wraps the command buffer GPU address and size as `AMDGPU_UCODE_ID_UMSCH_MM_CMD_BUFFER`.

The firmware-log debugfs read treats the log BO as a circular buffer with a small header containing read/write pointers, size, and wrap state. Reads copy one or two spans to userspace and advance the firmware-log read pointer.

## Dependencies

- Linux firmware loader, module firmware declaration, and debugfs.
- DRM exec/driver headers are included for surrounding AMDGPU integration.
- AMDGPU ring, fence, BO, writeback, PSP, firmware, and IP-block infrastructure.
- `amdgpu_umsch_mm.h` defines state and public helpers; `umsch_mm_v4_0.h` supplies version-specific functions.
- `amdgpu_ucode_request()` validates and loads the UMSCH firmware blob.

## Integration Points

- AMDGPU IP discovery registers `umsch_mm_v4_0_ip_block` for supported multimedia scheduler hardware.
- Version-specific UMSCH MM code implements `set_regs`, `load_microcode`, `set_hw_resources`, queue operations, and ring start/stop hooks consumed through macros.
- PSP firmware loading receives UMSCH ucode, data, and command-buffer descriptors through the generic ucode framework.
- Multimedia engines such as VCN/VPE use UMSCH MM for scheduling resources and queue operations.
- Debugfs exposes `amdgpu_umsch_fwlog` for firmware-side scheduler logs.

## Risks

- Supported VCN IP versions are explicitly whitelisted. New hardware requires adding cases and version-specific funcs.
- Firmware BO allocations are in VRAM with fixed alignments; failures must be unwound by the IP lifecycle, and repeated suspend/resume must not leak staged buffers.
- The ring casts `struct amdgpu_ring *` back to `struct amdgpu_umsch_mm *`; this relies on `ring` being the first field of `struct amdgpu_umsch_mm`.
- The debugfs log reader trusts firmware-updated pointers within bounds. Pointer validation prevents some corruption, but concurrent firmware writes can still race with reads.
- `umsch_mm_init()` frees the writeback slot on command-buffer failure but not after debug-log BO failure in the local function; lifecycle changes should audit unwind completeness.

## Test/Build Signals

- Build signal: `MODULE_FIRMWARE("amdgpu/umsch_mm_4_0_0.bin")` and UMSCH header references must resolve.
- Initialization signal: supported VCN 4.0.5/4.0.6 devices should complete early, software, and hardware init without firmware request or ring timeout errors.
- Firmware signal: PSP load tables should include UMSCH MM ucode/data entries when firmware load type is PSP.
- Runtime signal: packet submission followed by fence polling should complete before `adev->usec_timeout`.
- Debugfs signal: `amdgpu_umsch_fwlog` should return log bytes and advance `rptr` without out-of-bounds pointer errors.
