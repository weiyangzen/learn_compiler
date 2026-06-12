# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c

## Purpose

This file implements the AMDGPU GFX IP block for GFX 12.0 hardware. It wires the IP block lifecycle, firmware loading, RLC setup, CP graphics and compute engines, queue/ring initialization, MQD construction, interrupts, clock/power gating, reset handling, CU discovery, and diagnostic IP dumps.

The exported integration object is `gfx_v12_0_ip_block`, which identifies an `AMD_IP_BLOCK_TYPE_GFX` block with major version 12 and binds it to `gfx_v12_0_ip_funcs`.

## Important APIs/Data Structures

- `gfx_v12_0_ip_block`: Public IP block descriptor consumed by AMDGPU device discovery/bring-up.
- `gfx_v12_0_ip_funcs`: Lifecycle table with `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume, idle checks, clock/power gating hooks, and IP dump hooks.
- `gfx_v12_0_ring_funcs_gfx`, `gfx_v12_0_ring_funcs_compute`, `gfx_v12_0_ring_funcs_kiq`: Ring operation tables for graphics, compute, and KIQ rings. They define pointer access, IB/fence emission, VM flush, HDP flush, tests, reset hooks, cleaner shader emission, and begin/end use callbacks.
- `gfx_v12_0_kiq_pm4_funcs`: PM4 packet emitters for KIQ queue resource, map, unmap, query, and TLB invalidate operations.
- `gfx_v12_0_rlc_funcs`: RLC function table for safe mode, clear-state buffer generation, resume/stop/reset/start, and SPM VMID update.
- `gfx_v12_0_eop_irq_funcs`, `gfx_v12_0_priv_reg_irq_funcs`, `gfx_v12_0_bad_op_irq_funcs`, `gfx_v12_0_priv_inst_irq_funcs`: IRQ source handlers and enable/disable callbacks.
- `gc_reg_list_12_0`, `gc_cp_reg_list_12`, `gc_gfx_queue_reg_list_12`: Register lists used by IP dump allocation, capture, and printing.
- `golden_settings_gc_12_0` and `golden_settings_gc_12_0_rev0`: Golden register programming tables.
- `rlc_autoload_info[]`: Parsed table-of-contents metadata for RLC backdoor autoload firmware placement.
- MQD structures from included headers: `struct v12_gfx_mqd` and `struct v12_compute_mqd` are filled by `gfx_v12_0_gfx_mqd_init()` and `gfx_v12_0_compute_mqd_init()`.

## Control Flow

Initialization starts in `gfx_v12_0_early_init()`. It interprets `amdgpu_user_queue`, sets kernel/user queue availability, assigns `adev->gfx.funcs`, sizes the number of gfx/compute rings, installs KIQ PM4, ring, IRQ, RLC, MQD, and IMU function tables, initializes RLCG register access control, and requests firmware through `gfx_v12_0_init_microcode()`.

`gfx_v12_0_sw_init()` creates the software-side GFX topology. For IP versions 12.0.0 and 12.0.1 it sets one ME, one ME pipe, eight ME queues, one MEC, two MEC pipes, and four MEC queues per pipe. It enables user queues and cleaner shader support only after checking firmware version thresholds. It registers IRQ IDs, initializes ME/RLC/MEC resources, initializes gfx and compute rings, sets supported reset masks, initializes KIQ if MES KIQ is not used, initializes MQD storage, optionally allocates the RLC autoload buffer, runs GPU early config, allocates IP dump buffers, and creates GFX sysfs state.

`gfx_v12_0_hw_init()` performs hardware bring-up. For RLC backdoor autoload, it programs IMU RLC RAM when available and copies firmware images into the autoload buffer. For direct loading, it loads/starts IMU and disables GPA mode. PSP or backdoor autoload paths wait for RLC autoload completion. The function then programs golden registers, reads GB address config, configures RS64 start addresses for PSP load, enables gfxhub/GART, loads SMU firmware when needed for direct or backdoor RLC paths, initializes constants and VMID apertures, initializes doorbells, resumes RLC, reapplies TCP harvest placeholder logic, and resumes CP.

CP resume flows through `gfx_v12_0_cp_resume()`. Direct firmware mode loads PFP/ME/MEC RS64 firmware into VRAM BOs and programs instruction/data cache base registers. Doorbell ranges are configured, KIQ is resumed through MES or the local KIQ path, compute queues are mapped through KCQ resume, graphics queues are resumed through legacy ring setup or async KGQ setup, and each gfx/compute ring is tested.

Shutdown reverses these steps. `gfx_v12_0_hw_fini()` cancels idle work, drops IRQ references, disables queues through KGQ/KCQ/MES helpers, halts CP engines, disables GUI idle interrupts, disables GART, and clears `is_poweron`. `gfx_v12_0_sw_fini()` tears down rings, MQD storage, KIQ resources, PFP/ME/RLC/MEC BOs, autoload BOs, firmware references, sysfs, and IP dump allocations.

Ring command emission is packet-based. Graphics and compute rings emit PACKET3 IBs, fences, pipeline sync, TLB invalidates, VM flushes, register waits/writes, memory sync, NOPs, and `PACKET3_RUN_CLEANER_SHADER`. KIQ uses a write-data fence variant and queue-management PM4 packets.

## Dependencies

This file depends on Linux kernel facilities (`delay`, `kernel`, `firmware`, `module`, `pci`) and many AMDGPU-local headers: `amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_psp.h`, `amdgpu_smu.h`, `imu_v12_0.h`, `soc24.h`, `nvd.h`, GC register offset/mask headers, `soc24_enum.h`, GFX IRQ source IDs, `soc15.h`, `clearstate_gfx12.h`, `v12_structs.h`, `gfx_v12_0.h`, `nbif_v6_3_1.h`, `mes_v12_0.h`, `mes_userqueue.h`, and `amdgpu_userq_fence.h`.

It declares required firmware names for `gc_12_0_0` and `gc_12_0_1`: PFP, ME, MEC, RLC, TOC, and for 12.0.1 an RLC kicker variant. Runtime behavior depends on `adev->firmware.load_type`, PSP, IMU, SMU/DPM, MES, SDMA firmware, GFXHUB, NBIO, GMC, SR-IOV state, emulation mode, user queue settings, and multiple global AMDGPU feature flags.

## Integration Points

The main integration point is the IP block table consumed by the AMDGPU core. Early, software, hardware, suspend/resume, idle, clock gating, power gating, and dump callbacks are all exposed through `gfx_v12_0_ip_funcs`.

The file integrates with firmware management through `amdgpu_ucode_request()`, CP/RLC firmware header parsing, PSP TOC metadata, RLC backdoor autoload, and direct VRAM BO firmware loading. It integrates with memory management through GFXHUB GART enablement, GPU TLB flushes, VMID aperture programming, ring BOs, MQD BOs, EOP buffers, and firmware BOs.

Queue integration spans legacy kernel rings, MES-backed queue map/reset paths, KIQ PM4 queue management, user queue enablement via `userq_mes_funcs`, and scheduler fault notification on privileged fault interrupts. Interrupt integration registers GRBM/CP source IDs for EOP, bad opcode, privileged register, and privileged instruction events.

Diagnostic integration is provided by `gfx_v12_ip_dump()` and `gfx_v12_ip_print()`, which capture core, compute queue, and gfx queue register lists across selected ME/MEC/pipe/queue instances.

## Risks

- Firmware load mode branching is complex. Direct, PSP, RLC backdoor autoload, SR-IOV, IMU, SMU, MES, and emulation paths each skip or require different operations.
- Many routines write hardware registers under `srbm_mutex` or `grbm_idx_mutex`; missing selection restore or locking mistakes can route writes to the wrong ME/pipe/queue/SE/SH instance.
- `rlc_autoload_info[]` is global static state populated from the PSP TOC. Bad TOC parsing or stale entries can place firmware at wrong offsets.
- Ring pointer handling assumes doorbells for compute and supports 32-bit read pointers. Non-doorbell compute paths call `BUG()`.
- Cleaner shader support is gated only by firmware version checks in this file; unsupported firmware or hardware combinations could expose packet execution failures.
- Pipe reset support is intentionally disabled by `gfx_v12_pipe_reset_support()`, so per-queue reset falls back through MES and may return `-EOPNOTSUPP` if pipe reset is attempted.
- Several hardware assumptions are fixed for IP 12.0.0/12.0.1. Future GFX12 variants may need different topology, register programming, firmware thresholds, or GB address decoding.

## Test/Build Signals

Build signals include successful compilation with all included register headers and struct definitions, no missing firmware symbol references from `MODULE_FIRMWARE`, and no type drift in `v12_gfx_mqd` or `v12_compute_mqd` fields used here.

Runtime bring-up signals include successful `early_init`, `sw_init`, and `hw_init`; successful firmware requests; RLC autoload completion before timeout; valid nonzero `GB_ADDR_CONFIG`; GFXHUB enablement; successful RLC resume; successful CP resume; and passing `amdgpu_ring_test_helper()` for every gfx and compute ring.

Failure signals are explicit in logs: firmware request failures, BO allocation failures, RLC autoload timeout, instruction/data cache invalidation or priming failures, ring test timeouts, illegal opcode/register/instruction interrupts, and queue reset/remap failures. IP dump support provides post-failure register snapshots for core, compute queue, and gfx queue state.
