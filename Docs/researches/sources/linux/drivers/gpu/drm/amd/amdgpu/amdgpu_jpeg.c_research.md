# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.c

## Purpose
`amdgpu_jpeg.c` implements common JPEG block support: software init/fini, dynamic power gating around ring use, decode ring and IB tests, RAS poison interrupt dispatch, PSP SRAM update for DPG, debugfs/sysfs controls, IP state dumping, and JPEG command stream validation.

## Important APIs/Data Structures
- `amdgpu_jpeg_sw_init()` initializes idle work, power-gating lock, submission counter, and optional indirect SRAM BOs.
- `amdgpu_jpeg_ring_begin_use()` and `amdgpu_jpeg_ring_end_use()` ungate/gate JPEG around submissions using delayed idle work.
- `amdgpu_jpeg_dec_ring_test_ring()` writes a test register packet and polls for completion.
- `amdgpu_jpeg_dec_ring_test_ib()` submits a direct IB via `amdgpu_job_alloc_with_ib()` and validates register side effects.
- `amdgpu_jpeg_ras_sw_init()` and `amdgpu_jpeg_ras_late_init()` register RAS and enable poison IRQs.
- `amdgpu_jpeg_dec_parse_cs()` validates PACKETJ commands and register ranges.

## Control Flow
Software init allocates per-instance DPG SRAM buffers when PSP firmware loading and JPEG DPG are enabled. Ring begin increments a global submission count, cancels idle work, and ungates the IP. Ring end decrements the count and schedules idle work. The idle worker counts emitted fences across non-harvested rings and gates the block only when no fences or submissions remain. Ring and IB tests emit known register writes and poll/wait for expected values. CS parsing walks IB dwords in pairs, checks reserved bits, packet type, condition, and valid register range.

## Dependencies
The file depends on AMDGPU ring, fence, job, BO, PM, PSP firmware load, RAS, debugfs/sysfs, SOC15 register helpers, and JPEG packet macros from the included headers. It also relies on harvested instance masks and per-instance register tables initialized by version-specific code.

## Integration Points
Video decode initialization and ring tests call these helpers. KMS info and user command submission rely on the ring readiness and parser behavior. RAS infrastructure calls poison processing and late init. Debugfs exposes scheduling masks for multi-ring JPEG, while sysfs exposes supported reset masks. Coredump paths call JPEG state dump/print functions through IP callbacks.

## Risks
Power-gating correctness depends on balanced begin/end calls and accurate fence counts. Debugfs scheduling mask writes can disable rings immediately and rely on memory ordering. Register validation uses fixed ranges and excludes atomic registers; new hardware ranges must be updated. The direct IB test uses the VCN ring-test kernel job ID. Harvested instances must be skipped consistently to avoid touching absent hardware.

## Test/Build Signals
Builds should cover `CONFIG_DEBUG_FS` and sysfs attribute creation. Runtime signals include DPG BO allocation errors, ring test timeouts, IB fence timeouts, RAS IRQ registration failures, reset mask sysfs output, debugfs scheduling mask behavior, and CS parser rejection of invalid PACKETJ commands.
