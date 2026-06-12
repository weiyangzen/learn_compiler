# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c

## Purpose

This file implements the AMDGPU GFX 8.x graphics IP block for VI-era ASICs. It owns firmware loading, ASIC-specific golden register programming, graphics and compute ring setup, RLC/MEC/KIQ/KCQ queue bring-up, MQD programming, ring packet emission, reset/suspend/resume flows, clock and power gating, interrupt handling, and the exported `gfx_v8_0_ip_block` and `gfx_v8_1_ip_block` descriptors used by the AMDGPU IP framework.

The supported chip families are selected throughout the file by `adev->asic_type`, including Topaz/Iceland, Tonga, Fiji, Carrizo, Stoney, Polaris 10/11/12, and Vegam. Many paths are hardware tables or register programming sequences rather than general algorithms.

## Important APIs/Data Structures

- `gfx_v8_0_ip_block` and `gfx_v8_1_ip_block` are the public IP block descriptors. Both point at `gfx_v8_0_ip_funcs`.
- `gfx_v8_0_ip_funcs` provides the AMD IP lifecycle: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume, idle checks, soft reset stages, clockgating, powergating, and clockgating-state reporting.
- `gfx_v8_0_gfx_funcs` exposes GFX helpers for GPU clock snapshots, SE/SH selection, wave register dumps, ME/pipe/queue selection, and HDP flush mask calculation.
- `gfx_v8_0_ring_funcs_gfx`, `gfx_v8_0_ring_funcs_compute`, and `gfx_v8_0_ring_funcs_kiq` define command submission behavior for graphics, compute, and kernel interface queues. They bind ring pointer accessors, IB emission, fence emission, VM flushes, GDS switches, HDP flushes, ring tests, and recovery hooks.
- `iceland_rlc_funcs` binds the RLC callbacks used by the generic AMDGPU GFX layer: safe mode entry/exit, RLC init/resume/stop/reset/start, clear-state buffer sizing, clear-state buffer fill, CP table count, and SPM VMID updates.
- `gfx_v8_0_mqd_init()` fills a `struct vi_mqd` from a ring, including HQD base addresses, doorbell state, EOP buffer location, read/write pointer reporting, queue size, VMID, priorities, and KIQ activation.
- `gfx_v8_0_mqd_commit()` programs HQD/MQD register ranges from a `struct vi_mqd`; it is the one non-static function declared in `gfx_v8_0.h`.
- Static register tables such as `golden_settings_*`, `*_golden_common_all`, and `*_mgcg_cgcg_init` encode per-ASIC register masks and values for startup tuning.
- Static shader/register arrays such as `vgpr_init_compute_shader`, `sgpr_init_compute_shader`, `vgpr_init_regs`, `sgpr*_init_regs`, and `sec_ded_counter_registers` support the EDC/GPR workaround path.
- `amdgpu_gds_reg_offset[]` maps each VMID to its GDS/GWS/OA register offsets, and is used by VMID initialization and ring-level GDS switching.

## Control Flow

- `gfx_v8_0_early_init()` establishes the GFX instance count, number of graphics and compute rings, generic GFX helper table, ring function tables, IRQ function tables, GDS sizing, and RLC function table.
- `gfx_v8_0_sw_init()` configures MEC topology, registers IRQ source IDs, initializes SQ interrupt work, loads microcode, initializes RLC and MEC backing objects, initializes the graphics ring, enumerates enabled compute queues, initializes KIQ state, allocates MQD storage, derives GPU geometry, and records supported reset masks.
- `gfx_v8_0_init_microcode()` maps `adev->asic_type` to firmware names, requests PFP/ME/CE/RLC/MEC/MEC2 binaries, parses firmware headers, records feature versions, enables chained IB support when firmware supports it, copies RLC register-list metadata, and accounts firmware size for the common firmware table.
- `gfx_v8_0_gpu_early_init()` fills static geometry and memory-layout fields in `adev->gfx.config`, using hard-coded values for older ASICs and AtomBIOS-derived values for Polaris/Vegam. It also derives row-size bits for `gb_addr_config`.
- `gfx_v8_0_hw_init()` applies golden registers, initializes constants, resumes RLC, and resumes CP. CP resume initializes KIQ, graphics CP, KCQ compute queues, then tests the graphics, KIQ, and compute rings.
- Graphics CP resume programs `CP_RB0_*` ring registers, read/write pointer reporting, doorbells, the graphics ring base, clear-state preamble packets, context control, raster config, and CE partition base.
- Compute/KIQ resume initializes MQDs for KIQ and KCQ rings, selects the relevant SRBM queue, programs MQDs or restores backed-up MQDs during reset/suspend, sets MEC doorbell ranges, emits KIQ `SET_RESOURCES` and `MAP_QUEUES` packets, and enables MEC parsing.
- `gfx_v8_0_constants_init()` programs address config, tiling tables, raster backend state, CU information, SH memory settings, compute VMIDs, GDS VMIDs, FIFO sizes, and SPI priority. Tiling setup is a large ASIC switch that writes `GB_TILE_MODE*` and `GB_MACROTILE_MODE*`.
- RLC resume stops and resets RLC, initializes power-gating support and save/restore lists when applicable, then starts RLC. SR-IOV VF mode limits the path to clear-state-buffer setup.
- Suspend/hardware fini disables IRQs, unmaps KCQs through KIQ, skips direct hardware shutdown for SR-IOV VFs, otherwise enters RLC safe mode, disables CP when idle, stops RLC when idle, and exits safe mode.
- Soft reset is split into `check_soft_reset`, `pre_soft_reset`, `soft_reset`, and `post_soft_reset`. It detects busy GRBM/SRBM units, halts RLC/CP and deactivates compute HQDs before reset, toggles GRBM/SRBM soft-reset bits, then restores KIQ/KCQ, graphics CP, ring tests, and RLC.
- Ring emitters construct GFX8 packet streams for IBs, fences, VM flushes, HDP flushes, GDS switches, pipeline sync, context control, memory sync, register reads/writes, wave limits, and soft recovery.
- Interrupt setup binds EOP, privileged register fault, privileged instruction fault, CP ECC/EDC, and SQ message sources. EOP interrupts advance fences; privileged access faults notify the relevant DRM scheduler; SQ messages may be deferred to workqueue context so `SQ_EDC_INFO` can be read after selecting the affected SE/SH/CU.

## Dependencies

- Linux kernel facilities visible in the includes: delays, firmware loading, module firmware declarations, PCI IDs/revisions, and kernel support headers.
- AMDGPU core headers visible in the file: `amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_ring.h`, `amdgpu_ucode.h`, `amdgpu_atombios.h`, `atombios_i2c.h`, `vi.h`, `vi_structs.h`, `vid.h`, and `clearstate_vi.h`.
- Register definition headers for GMC, OSS, BIF, GCA/GFX8, DCE, SMU, and interrupt source IDs provide `mm*`, `ix*`, field masks, packet macros, and source IDs.
- Firmware files are declared with `MODULE_FIRMWARE()` for Carrizo, Stoney, Tonga, Topaz, Fiji, Polaris 10/11/12, and Vegam CE/PFP/ME/MEC/MEC2/RLC binaries. Polaris paths first try `_2.bin` variants and fall back to base names when optional firmware is absent.
- The file relies on generic AMDGPU subsystems for rings, fences, IB allocation/scheduling, writeback memory, BO allocation, KIQ/MQD allocation, RLC clear-state buffers, firmware bookkeeping, doorbells, VM/TLB flush emission, AtomBIOS GFX info and I2C transactions, DPM/SMU clock/power gating, and DRM scheduler fault reporting.

## Integration Points

- The AMDGPU IP discovery/lifecycle machinery consumes `gfx_v8_0_ip_block` and `gfx_v8_1_ip_block`, then calls the function table stages to initialize, suspend, resume, reset, and gate the GFX block.
- The ring scheduler integrates through `amdgpu_ring_init()` and the three ring function tables. Graphics, compute, and KIQ rings all share some helpers but differ in pointer updates, fence packet formats, IB packet formats, and supported operations.
- Firmware loading integrates with the driver-wide `adev->firmware.ucode[]` table and `adev->firmware.fw_size` accounting. RLC firmware metadata also drives clear-state and register save/restore setup.
- Queue management integrates with MEC/KIQ/KCQ hardware through MQD allocation, `gfx_v8_0_mqd_init()`, `gfx_v8_0_mqd_commit()`, KIQ `MAP_QUEUES`, and doorbell range programming.
- Power management integrates with RLC safe mode, register save/restore, CP/RLC light sleep, MGCG/MGLS/CGCG/CGLS, PowerPlay/SMU messages, and per-ASIC power-gating bits.
- Error reporting integrates with AMDGPU IRQ registration and DRM scheduler fault handling. EOP IRQs drive fence completion, while privileged command stream faults mark the corresponding scheduler as faulted.
- Debug and profiling-style consumers integrate through wave data reads, SGPR reads, GPU clock counter snapshots, CU information, backend/raster config caching, and SQ interrupt parsing.

## Risks

- The file is highly ASIC-specific. Many register tables and switch cases must match hardware stepping behavior, and an incorrect chip selection can program invalid tiling, raster, clockgating, or firmware behavior.
- Firmware handling is fragile because CP, RLC, MEC, feature versions, jump table sizes, RLC save/restore offsets, and optional MEC2 or Polaris `_2.bin` fallback logic must remain consistent.
- MQD/HQD programming is order-sensitive. `gfx_v8_0_mqd_commit()` writes register ranges directly, disables write-pointer polling, applies Tonga-specific EOP exceptions, and finally activates the HQD; changing the sequence could hang compute queues.
- Reset and suspend paths depend on timeout polling and current hardware state. Busy CP/RLC blocks cause shutdown paths to skip halts, and compute queue deactivation can time out.
- SR-IOV VF paths intentionally avoid or alter direct register access. Paths using `RREG32_NO_KIQ`, reduced hardware fini work, chained IB metadata, and suspend-specific ring clearing need separate validation.
- Clock and power gating manipulate shared hardware state through safe mode, SERDES commands, SMU messages, and idle interrupts. Ordering matters when enabling CGCG/CGLS after MGCG and disabling them in reverse.
- Ring packet sizes in function tables must cover worst-case emitters. If emitters grow without updating `emit_frame_size` or `emit_ib_size`, command submission can underrun reserved ring space.
- Several paths use `BUG_ON()` or direct hardware polling in low-level helpers. Malformed RLC firmware register lists or unexpected counts can turn data issues into hard failures.

## Test/Build Signals

- Build signal: the file must compile with all included AMDGPU register headers and export the two IP block descriptors plus the non-static `gfx_v8_0_mqd_commit()` symbol expected by the header.
- Firmware signal: driver probe must find the declared firmware for the selected ASIC, parse headers, and log no `gfx8: Failed to load firmware ... gfx firmware` error.
- Initialization signal: `gfx_v8_0_sw_init()` and `gfx_v8_0_hw_init()` should complete, ring initialization should succeed for graphics, KIQ, and enabled compute queues, and RLC/MEC BO allocation should not fail.
- Runtime ring signal: `gfx_v8_0_cp_test_all_rings()` runs scratch-register ring tests for graphics and KIQ and attempts tests on compute rings; `gfx_v8_0_ring_test_ib()` validates IB execution by writing a known value to writeback memory.
- Reset signal: check/pre/soft/post reset should restore KIQ/KCQ, graphics CP, RLC, and ring tests without timeout messages or failed queue deactivation.
- Interrupt signal: EOP interrupts should process fences for graphics and matching compute rings; privileged register/instruction faults should report command stream errors and fault the right scheduler; SQ messages should print decoded SE/SH/CU/wave information.
- Power-management signal: clockgating and powergating transitions should enter and exit RLC safe mode, complete SERDES waits, and leave reported clockgating flags consistent with the programmed registers.
