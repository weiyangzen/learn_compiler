# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c

## Purpose

`gfx_v12_1.c` implements the AMDGPU GFX IP block for GC/GFX 12.1.0 hardware. It wires the block into the AMDGPU IP lifecycle, loads or stages graphics firmware, initializes RLC and MEC/compute queues, configures XCC-local registers, sets up compute and KIQ ring behavior, handles relevant interrupts, and exposes XCP partition suspend/resume hooks.

The file is compute-heavy: it configures MEC/RS64 firmware, KIQ/KCQ queue mapping, MQDs, doorbells, VMIDs, TLB invalidation, fences, and ring tests. It also programs graphics constants such as RB/CU bitmaps, shader memory bases, clock/power gating controls, and RLC clear-state buffers.

## Important APIs and Data Structures

- `const struct amdgpu_ip_block_version gfx_v12_1_ip_block` is the exported IP-block descriptor for AMDGPU registration. It identifies the block as `AMD_IP_BLOCK_TYPE_GFX`, version `12.1.0`, and points to `gfx_v12_1_ip_funcs`.
- `struct amdgpu_xcp_ip_funcs gfx_v12_1_xcp_funcs` exports XCP suspend/resume callbacks for per-partition GFX control.
- `gfx_v12_1_ip_funcs` supplies the AMD IP lifecycle callbacks: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, `suspend`, `resume`, idle checks, clockgating, and powergating.
- `gfx_v12_1_gfx_funcs` supplies GFX-specific helpers for GPU clock counters, SE/SA selection, wave debug reads, ME/pipe/queue selection, perfmon clock updates, XCC-per-XCP discovery, and IH-node-to-XCC mapping.
- `gfx_v12_1_rlc_funcs` supplies RLC operations: enabled check, safe mode, clear-state buffer accessors, resume/stop/reset/start, and SPM VMID update.
- `gfx_v12_1_ring_funcs_compute` and `gfx_v12_1_ring_funcs_kiq` define ring callback surfaces for compute and KIQ rings, including pointer access, doorbell writes, IB/fence emission, VM flush, register waits, ring tests, and memory sync.
- `gfx_v12_1_kiq_pm4_funcs` builds PM4 packets for KIQ resource setup, queue map/unmap, status query, and TLB invalidation.
- `struct v12_1_compute_mqd` is the hardware MQD format initialized by `gfx_v12_1_compute_mqd_init()`.
- `rlc_autoload_info[]` caches parsed RLC table-of-contents metadata for firmware backdoor autoload staging.

## Control Flow

Initialization begins in `gfx_v12_1_early_init()`. It chooses whether kernel/user queues are disabled from `amdgpu_user_queue`, assigns `adev->gfx.funcs`, computes `num_compute_rings`, installs KIQ, ring, IRQ, RLC, MQD, and IMU function tables, initializes RLCG register access metadata, and requests firmware through `gfx_v12_1_init_microcode()`.

Software initialization in `gfx_v12_1_sw_init()` configures MEC topology, registers IRQ source IDs, initializes RLC clear-state resources, initializes MEC EOP/firmware buffers, lays out compute rings per XCC/MEC/pipe/queue, initializes KIQ and MQD storage per XCC, allocates firmware autoload or direct-load BOs depending on `adev->firmware.load_type`, runs early GPU config, and registers GFX sysfs state.

Hardware initialization in `gfx_v12_1_hw_init()` follows the selected firmware path. RLC backdoor autoload copies SDMA, GFX, MES, and TOC firmware into a VRAM autoload BO and starts RLC bootloading. Direct firmware load prepares IMU state and disables GPA mode. PSP/backdoor paths wait for RLC autoload completion. The function then marks power-on, reads GB address config, optionally configures RS64 start addresses, enables GFXHUB/GART, writes golden registers, initializes constants and VMID shader memory bases, initializes doorbells, resumes RLC, reapplies TCP harvesting placeholder logic, and resumes CP/KIQ/KCQ compute queues.

CP resume is split by partition/XCC. `gfx_v12_1_cp_resume()` handles XCP partition setup and then calls `gfx_v12_1_xcc_cp_resume()` with an XCC mask. Per XCC, direct-load firmware is loaded through RS64 BOs if needed, doorbell ranges are configured, MEC compute is enabled, either MES KIQ or legacy KIQ is initialized, KCQs are initialized and enabled, and every compute ring is tested.

Shutdown runs through `gfx_v12_1_hw_fini()`, which releases privileged IRQ enables, disables user-queue EOP IRQs, finalizes each XCC with KCQ/MES KIQ shutdown and compute disable, disables GFXHUB GART, and clears `gfx.is_poweron`. `gfx_v12_1_sw_fini()` frees rings, MQDs, KIQ resources, RLC/MEC BOs, autoload buffers, firmware, and sysfs.

Ring operations emit PM4 packets from `gfx_v12_1_pkt.h`. Compute IB emission uses `PACKET3_INDIRECT_BUFFER`; regular fences use `PACKET3_RELEASE_MEM`; KIQ fences use `PACKET3_WRITE_DATA`; memory sync uses `PACKET3_ACQUIRE_MEM`; register wait/write helpers use `PACKET3_WAIT_REG_MEM`, `PACKET3_COPY_DATA`, and `PACKET3_WRITE_DATA`.

Interrupt flow is callback-driven. Late init enables privileged fault IRQs and user-queue EOP interrupts. EOP IRQ processing either forwards MES user queue fence interrupts by doorbell offset or maps IH ring/node IDs back to XCC/ME/pipe/queue and processes the matching ring fence. Privileged register/instruction faults mark matching ring schedulers faulty. RLC poison interrupts inspect RLC FED status across XCCs and dispatch a RAS interrupt for GFX or SDMA.

## Dependencies

This file depends on AMDGPU core types and helpers from `amdgpu.h`, `amdgpu_gfx.h`, `amdgpu_psp.h`, `amdgpu_smu.h`, `amdgpu_atomfirmware.h`, `amdgpu_userq_fence.h`, `amdgpu_ras_mgr.h`, `soc15.h`, and `soc_v1_0.h`.

Hardware register offsets and masks come from `gc/gc_12_1_0_offset.h`, `gc/gc_12_1_0_sh_mask.h`, and SOC/IP enum headers. PM4 packet encodings are imported from `gfx_v12_1_pkt.h`. Firmware/header layouts come from AMDGPU firmware structures and `v12_structs.h`. Clear-state data comes from `clearstate_gfx12.h`; IMU and MES integration comes from `imu_v12_1.h` and `mes_v12_1.h`.

The implementation assumes AMDGPU infrastructure for buffer objects, ring allocation/submission, fences, IRQ registration, GART/GFXHUB, VM hub TLB flushing, XCP partition management, SR-IOV policy, RAS dispatch, doorbells, and module firmware loading.

## Integration Points

- AMDGPU IP discovery uses `gfx_v12_1_ip_block` from `gfx_v12_1.h`.
- XCP partition code uses `gfx_v12_1_xcp_funcs` to suspend or resume selected XCC instances.
- Firmware loading integrates with `amdgpu_ucode_request()`, PSP TOC metadata, RLC firmware parsing, MEC firmware parsing, IMU microcode loading, and optional RLC backdoor autoload.
- Queue management integrates with AMDGPU ring setup, KIQ PM4 helpers, MES KIQ alternatives, MQD initialization, KCQ enable/disable helpers, and KFD-facing compute queue ownership.
- VM and memory management integrate with GFXHUB GART enablement, GPU TLB flush emission, VMID shader-memory base programming, and memory synchronization packets.
- Interrupt integration uses `amdgpu_irq_add_id()`, IRQ source function tables, AMDGPU fence processing, scheduler fault notification, user queue fence IRQ handling, and RAS manager dispatch.
- Power and clock management integrate with AMDGPU powergating/clockgating states, SMU/GFXOFF controls, and RLC safe mode.

## Risks

- Firmware paths are complex and mode-dependent. PSP, direct load, and RLC backdoor autoload each require different BOs, register programming, and completion checks.
- Multi-XCC indexing is pervasive. Incorrect `xcc_mask`, `GET_INST(GC, xcc_id)`, doorbell range, or ring index arithmetic can misprogram another instance or lose interrupts.
- Ring PM4 packet sizes must match `emit_frame_size`, KIQ PM4 size constants, and hardware packet formats. Mismatches can corrupt command streams.
- Several hardware waits use microsecond polling and return timeouts only in some paths. For example, `gfx_v12_1_wait_for_rlc_autoload_complete()` ignores per-XCC return values and always returns `0`, which weakens error propagation.
- Some code is explicitly incomplete or placeholder-like: TCP harvest and TCC info are empty, XCCs-per-XCP always returns `1`, and XCP resume notes missing golden-register initialization.
- SR-IOV, MES KIQ, user queues, and reset/suspend paths branch significantly. Changes must preserve behavior for VF, reset, suspend, and partitioned modes.
- Register programming often assumes the correct GRBM/SRBM selection state and lock coverage. Missing mutex coverage around selected register accesses can affect the wrong queue or VMID.

## Test and Build Signals

- Compile coverage should include this file with the referenced generated register headers and firmware structures; missing macros, packet constants, or exported declarations will fail at build time.
- Runtime ring smoke tests are built in: `gfx_v12_1_ring_test_ring()` writes `SCRATCH_REG0`, and `gfx_v12_1_ring_test_ib()` schedules a WRITE_DATA IB and verifies writeback.
- Hardware init provides timeout/error signals for RLC autoload completion, MEC data/instruction cache invalidation, ring initialization, firmware BO allocation, IRQ registration, GFXHUB enablement, RLC resume, CP resume, and ring test helpers.
- Interrupt behavior can be validated by EOP fence completion, privileged register/instruction fault injection, and RLC poison/RAS interrupt paths.
- Suspend/resume and GPU reset should exercise MQD backup/restore, KIQ/KCQ reinitialization, doorbell programming, and per-XCC finalization.
- No standalone unit tests are present in this file; meaningful validation requires kernel build plus hardware or emulator execution on GFX 12.1.0-capable configurations.
