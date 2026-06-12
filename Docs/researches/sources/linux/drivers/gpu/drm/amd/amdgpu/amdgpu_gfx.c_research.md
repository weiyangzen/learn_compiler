# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c

## Purpose
`amdgpu_gfx.c` implements shared graphics IP helpers for AMDGPU: graphics and compute queue ownership, KIQ/KCQ/KGQ setup and teardown, MQD allocation, GFXOFF power gating controls, CP firmware registration, RAS plumbing, KIQ register access, HDP flushing, XCP/partition sysfs controls, cleaner shader isolation, workload power-profile switching, CSB preamble generation, and debugfs scheduler masks. ASIC-specific code supplies the low-level packet and register callbacks; this file coordinates common policy and state in `adev->gfx`.

## Important APIs/Data Structures
- Queue helpers: `amdgpu_gfx_mec_queue_to_bit`, `amdgpu_queue_mask_bit_to_mec_queue`, `amdgpu_gfx_is_mec_queue_enabled`, `amdgpu_gfx_compute_queue_acquire`, and `amdgpu_gfx_graphics_queue_acquire`.
- KIQ/KQ lifecycle: `amdgpu_gfx_kiq_init_ring`, `amdgpu_gfx_kiq_init`, `amdgpu_gfx_mqd_sw_init`, `amdgpu_gfx_enable_kcq`, `amdgpu_gfx_disable_kcq`, `amdgpu_gfx_enable_kgq`, and `amdgpu_gfx_disable_kgq`.
- Power and fault APIs: `amdgpu_gfx_off_ctrl`, `amdgpu_get_gfx_off_status`, `amdgpu_gfx_ras_sw_init`, `amdgpu_gfx_cp_ecc_error_irq`, `amdgpu_kiq_rreg`, `amdgpu_kiq_wreg`, and `amdgpu_kiq_hdp_flush`.
- User controls: sysfs handlers for compute partitioning, cleaner shader, enforced isolation, reset masks, and debugfs scheduler masks.
- State is centered on `struct amdgpu_gfx`, `struct amdgpu_kiq`, `struct amdgpu_ring`, `struct amdgpu_gfx_ras`, and XCP/MES/KFD fields reachable from `adev`.

## Control Flow
Queue acquisition first converts MEC/ME pipe and queue coordinates into bitmaps, optionally distributing rings across pipes depending on module parameters and hardware generation. KIQ setup acquires an unused MEC queue, initializes the ring, and allocates EOP/MQD resources. KCQ/KGQ enable paths either route through MES legacy queue mapping or emit KIQ PM4 packets to set resources and map queues, followed by ring tests to confirm processing; disable paths emit unmap packets or call MES unmap.

GFXOFF control uses a mutex-protected reference count. Disable requests cancel delayed enable work and call SMU power-gating off; enable requests decrement the count and either enable immediately or schedule delayed work. KIQ register operations allocate ring space, emit read/write packets, poll fences, and bail out early during reset or interrupt context. Sysfs handlers validate requested partition/isolation modes, take reset-domain locks for partition switching, and then call XCP, MES, PM runtime, or cleaner shader job helpers.

## Dependencies
This file depends on the core AMDGPU device/ring/job/firmware/RAS/reset infrastructure and includes `amdgpu_gfx.h`, `amdgpu_rlc.h`, `amdgpu_ras.h`, `amdgpu_reset.h`, `amdgpu_xcp.h`, `amdgpu_xgmi.h`, `amdgpu_mes.h`, and `nvd.h`. It also relies on kernel firmware loading, runtime PM, delayed work, debugfs, sysfs, fences, and DRM scheduler objects.

## Integration Points
Graphics ASIC implementations fill `adev->gfx.funcs`, KIQ PM4 callbacks, firmware pointers, ring functions, and RAS callbacks consumed here. MES integration replaces some KIQ queue/register paths when MES rings are ready. KFD integration appears in enforced isolation and RAS ECC signaling. GMC/HDP integration appears in KIQ HDP flush masks and KIQ/MES register wait paths. XCP integration exposes compute partition modes and cleaner shader execution per partition.

## Risks
Queue bitmap policy must remain consistent with ring array indexing, XCC partitioning, and hardware queue constraints. KIQ polling paths can deadlock recovery if they wait during reset, so the reset/interrupt bailouts are critical. GFXOFF and KFD isolation reference counts can underflow or leave hardware in the wrong scheduling/power state if callers are imbalanced. Sysfs setters change global GPU partition/isolation behavior and must reject resets, suspend, unsupported modes, and invalid partition counts. MQD allocation failure paths allocate multiple ring resources and can leak if future edits do not unwind carefully.

## Test/Build Signals
Build signals include `CONFIG_DEBUG_FS` gates, available `ring->funcs` callbacks, MES enable flags, XCP manager presence, and firmware load type. Runtime signals include KIQ ring tests after queue map/unmap, sysfs return codes, RAS registration and IRQ dispatch, fence polling timeouts, cleaner shader fence completion, and debugfs scheduler mask visibility when multiple rings exist.
