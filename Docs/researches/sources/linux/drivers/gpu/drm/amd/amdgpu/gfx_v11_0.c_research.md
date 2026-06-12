# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c

## Purpose

This file is the main AMDGPU GFX11 implementation. It defines the GFX11 IP block lifecycle, firmware loading, RLC/CP bring-up, graphics and compute ring setup, MQD programming, interrupts, reset paths, clock/power gating, debug dumps, CU/RB discovery, user queues, and cleaner shader integration for GC 11.0.x and 11.5.x devices.

## Important APIs/Data Structures

- `gfx_v11_0_ip_block`: exported `amdgpu_ip_block_version` for AMD IP block registration.
- `gfx_v11_0_ip_funcs`: lifecycle callbacks for early/late init, software init/fini, hardware init/fini, suspend/resume, idle wait, soft reset, clock/power gating, and IP-state dump/print.
- `gfx_v11_0_ring_funcs_gfx`, `gfx_v11_0_ring_funcs_compute`, `gfx_v11_0_ring_funcs_kiq`: ring operation tables for graphics, compute, and KIQ queues.
- `gfx_v11_0_gfx_funcs`: GFX helper table for GPU clock counter, SE/SH selection, wave reads, ME/pipe/queue selection, perf clock updates, shadow info, and HDP flush masks.
- `gfx_v11_0_rlc_funcs`: RLC callback table for clear-state buffer, safe mode, SPM VMID, and related RLC operations.
- Register dump lists: `gc_reg_list_11_0`, `gc_cp_reg_list_11`, and `gc_gfx_queue_reg_list_11`.
- Firmware declarations: many `MODULE_FIRMWARE` entries for PFP, ME, MEC, RLC, kicker, and TOC images across GC 11.0.0 through 11.5.4.
- Queue descriptors: `struct v11_gfx_mqd` and `struct v11_compute_mqd` are initialized by `gfx_v11_0_gfx_mqd_init` and `gfx_v11_0_compute_mqd_init`.
- Cleaner shader fields: `adev->gfx.cleaner_shader_ptr`, `cleaner_shader_size`, `enable_cleaner_shader`, and `cleaner_shader_gpu_addr`.
- Variant RAS hook: `gfx_v11_0_3_ras` is assigned for GC 11.0.3.

## Control Flow

Initialization begins with `gfx_v11_0_early_init`, which installs function tables for rings, IRQs, GDS, RLC, MQD, KIQ PM4, and IMU, then initializes microcode and GPU configuration. `gfx_v11_0_sw_init` configures queue topology, optional user queue support, cleaner shader eligibility based on IP and firmware versions, IRQ source IDs, RLC/MEC software objects, graphics and compute rings, KIQ, MQDs, optional RLC autoload buffers, RAS, sysfs, and IP dump buffers.

Hardware initialization in `gfx_v11_0_hw_init` uploads the cleaner shader payload, handles RLC backdoor/PSP/direct firmware loading paths, waits for RLC autoload when needed, enables the GFX hub, programs golden registers, loads SMU firmware in direct/backdoor paths, initializes constants and VMID/GDS apertures, selects the CP firmware architecture, initializes doorbells, resumes RLC, reapplies harvest-related configuration, and resumes CP.

CP resume loads or configures PFP/ME/MEC firmware depending on direct, PSP, backdoor, and RS64 modes. Graphics resume programs ring buffer registers, doorbells, read/write pointer backing addresses, activates rings, and emits a clear-state preamble. Compute resume enables MEC, initializes KCQ/KIQ MQDs, maps queues, and enables kernel compute queues. Ring operation callbacks then emit PM4 packets for IBs, fences, VM flushes, TLB invalidation, GDS switches, HDP flushes, memory sync, context control, preemption, register reads/writes, and cleaner shader launch.

Interrupt flow registers CP EOP, bad opcode, privileged register, privileged instruction, and RLC GC FED interrupt sources. EOP interrupts either process user-queue fences by doorbell offset or decode `entry->ring_id` into ME/pipe/queue and process the matching ring fence. Privileged faults log an error and mark the matching scheduler as faulted. RLC GC FED IRQs dispatch through `adev->gfx.ras` when a variant table is installed.

Shutdown paths reverse initialization. `gfx_v11_0_hw_fini` cancels idle work, releases IRQs, disables queues/MES KIQ when hardware is accessible, handles SR-IOV VF special behavior, disables CP and GUI idle interrupts, disables GART through gfxhub, and marks GFX power off. `gfx_v11_0_sw_fini` finalizes rings, MQDs, KIQ, cleaner shader state, firmware BOs, RLC/MEC objects, RLC autoload buffers, sysfs, and IP dump memory.

## Dependencies

- Linux kernel headers: delay, kernel, firmware, module, and PCI.
- AMDGPU core headers: `amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_psp.h`, `amdgpu_smu.h`, MES/user queue/fence headers, NBIO, SOC15/SOC21 helpers, and IMU support.
- GFX11 generated register headers: `gc/gc_11_0_0_offset.h`, `gc/gc_11_0_0_sh_mask.h`, SMUIO headers, and GFX interrupt source IDs.
- Data/firmware helpers: clear-state data from `clearstate_gfx11.h`, MQD layouts from `v11_structs.h`, cleaner shader data from `gfx_v11_0_cleaner_shader.h`, and GFX11.0.3 RAS from `gfx_v11_0_3.h`.
- Heavy use of AMDGPU infrastructure: BO allocation, rings, fences, IRQs, RAS, MES, PSP firmware loading, SMU firmware loading, reset helpers, doorbells, GART/gfxhub, KIQ/KCQ mapping, and register access macros.

## Integration Points

- The exported `gfx_v11_0_ip_block` plugs this file into the AMDGPU IP-block manager.
- Firmware loading integrates with `amdgpu_ucode_request`, PSP TOC data, direct CP/RLC loads, RLC backdoor autoload, IMU setup, and RS64 firmware/data BOs.
- Queue setup integrates with AMDGPU scheduling through `amdgpu_ring_init`, kernel graphics queues, kernel compute queues, KIQ PM4 helpers, MES legacy queue map/unmap/reset paths, and user queue functions when firmware versions allow.
- RAS integrates with common AMDGPU RAS setup and variant-specific `gfx_v11_0_3_ras`.
- Cleaner shader integration uploads a GFX11 hex blob and exposes `emit_cleaner_shader` in both graphics and compute ring function tables, where it emits `PACKET3_RUN_CLEANER_SHADER`.
- Debug/dump integration allocates per-core, per-compute-queue, and per-gfx-queue register snapshots and prints them with `drm_printer`.
- Power management integrates clock gating, power gating, RLC safe mode, SMU handshake control, GFXOFF-related behavior, and GUI idle interrupt handling.

## Risks

- Firmware-version gates are central to RS64, user queues, per-queue reset, CP shadow, and cleaner shader enablement. Incorrect thresholds can enable unsupported firmware features or disable working ones.
- The file has several ASIC-specific switch statements. Adding a new GC 11.x revision requires coordinated updates across firmware declarations, early init, queue topology, cleaner shader gates, clock/power behavior, and reset support.
- Register programming relies on precise indexed selection via `soc21_grbm_select`, `srbm_mutex`, and `grbm_idx_mutex`. Missed restore to broadcast/default selection can corrupt later accesses.
- RLC autoload uses a static `rlc_autoload_info` array populated from TOC data. Incorrect TOC parsing or stale entries can produce wrong firmware copy offsets.
- Cleaner shader setup depends on firmware support and correct GPU address programming in KIQ resource packets.
- Per-queue reset paths first try MES reset and then pipe reset, but pipe reset support is explicitly disabled with a warning, so actual recovery depends heavily on MES and full reset fallback.
- SR-IOV VF paths intentionally skip or alter some hardware-finalization steps; PF/VF differences must be preserved.
- Several timeout loops return `-EINVAL` or `-ETIMEDOUT`; hangs or slow emulation can expose marginal timeout assumptions.

## Test/Build Signals

- Build should compile with all referenced generated register headers, firmware IDs, structures, and callback tables available.
- Probe tests should verify successful `early_init`, `sw_init`, `hw_init`, firmware load, RLC resume, CP resume, ring tests, and IB tests for supported GC 11.0.x/11.5.x devices.
- Runtime validation should exercise graphics, compute, and KIQ rings; EOP fence interrupts; VM/TLB flushes; cleaner shader emission; suspend/resume; soft reset; and IP dump paths.
- Firmware matrix testing should cover PSP, direct, and RLC backdoor autoload modes, plus RS64 and non-RS64 firmware headers.
- RAS testing should cover GFX11.0.3 FED interrupts and ensure dispatch through the variant RAS table.
- Negative signals include firmware request failures, RLC autoload timeout, ring test/IB test failures, fence interrupts not matching rings, CP/MEC hangs after queue reset, and incorrect CU/RB topology reported through device info.
