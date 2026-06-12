# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5bafd8592deb_0001: lines 1-7601
- chunk_e8a953e6a1e8_0002: lines 7602-7916

## Synthesized Findings

### chunk_5bafd8592deb_0001 lines 1-7601

# Chunk Research: chunk_5bafd8592deb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`  
Line range: 1-7601

## Scope and Purpose

This chunk contains almost all of the AMDGPU GFX9 IP implementation up to the start of the ring function table tail. It declares firmware dependencies for Vega10/Vega12/Vega20/Raven/Picasso/Raven2/Arcturus/Renoir/Green Sardine/Aldebaran, defines GFX9 register lists, RAS subblock mappings, golden register tables, KIQ packet helpers, firmware loading, software and hardware init/fini, RLC/CP bring-up, clock and power gating, ring PM4 emission helpers, queue reset, interrupt handling, RAS error counting/injection, and IP dump support.

The chunk is the main implementation behind the `gfx_v9_0` AMD IP block. It wires `struct amd_ip_funcs`, `struct amdgpu_gfx_funcs`, `struct amdgpu_rlc_funcs`, KIQ PM4 callbacks, and the GFX/software-GFX ring function tables that the rest of AMDGPU uses during device init, scheduling, reset, diagnostics, and RAS handling.

## APIs and Entry Points

- IP block lifecycle callbacks are assembled in `gfx_v9_0_ip_funcs`: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume aliases, idle/wait/soft-reset, clockgating/powergating setters, and IP dump/print callbacks.
- `gfx_v9_0_early_init()` selects GFX function pointers, ring counts, KIQ PM4 callbacks, ring/IRQ/GDS/RLC function tables, RLCG access control, then loads firmware via `gfx_v9_0_init_microcode()`.
- `gfx_v9_0_sw_init()` creates IRQ sources, initializes RLC/MEC BOs, GFX rings, optional MCBP software rings and muxer, compute rings, KIQ, MQDs, early GPU config, RAS, IP dump buffers, and sysfs.
- `gfx_v9_0_hw_init()` loads the cleaner shader, programs golden registers when not SR-IOV VF, initializes constants/TCP config, resumes RLC, resumes CP/KIQ/GFX/KCQ, and applies GFX9.4.2 power-brake setup.
- `gfx_v9_0_late_init()` enables command-stream fault IRQs, runs ECC/RAS workarounds, and initializes debug trap config.
- Ring API callbacks in this chunk include rptr/wptr access, IB emission for GFX and compute, fences, VM flush, pipeline sync, GDS switch, HDP flush, context control, preemption, cleaner shader, register read/write/wait, soft recovery, reset for KGQ/KCQ, and NOP insertion.
- RAS APIs exported through `gfx_v9_0_ras_ops` include `gfx_v9_0_ras_error_inject()`, `gfx_v9_0_query_ras_error_count()`, and `gfx_v9_0_reset_ras_error_count()`.
- KIQ PM4 APIs in `gfx_v9_0_kiq_pm4_funcs` emit SET_RESOURCES, MAP_QUEUES, UNMAP_QUEUES, QUERY_STATUS, INVALIDATE_TLBS, and reset-HW-queue sequences.

## Major Data and State

- Firmware state is stored in `adev->gfx.{pfp_fw,me_fw,ce_fw,rlc_fw,mec_fw,mec2_fw}` and version/feature fields populated through shared microcode helpers.
- GFX configuration state is filled in `adev->gfx.config`, including GB address config fields, tile pipes, banks, RB counts, CU info, FIFO sizes, and backend masks.
- Ring state lives in `adev->gfx.gfx_ring[]`, `adev->gfx.sw_gfx_ring[]`, `adev->gfx.compute_ring[]`, and `adev->gfx.kiq[0].ring`, with doorbell indices, MQD addresses, EOP buffers, scheduler readiness, rptr/wptr writeback addresses, and reset capability masks.
- RLC state includes clear-state data, CSB buffers, CP jump table BOs for APUs, save/restore lists, RLCG register access metadata, safe mode, and RLC firmware control.
- MEC state includes compute queue ownership bitmap, HPD/EOP BO, copied MEC firmware BO, MQD backups, and queue topology (`num_mec`, `num_pipe_per_mec`, `num_queue_per_pipe`).
- Power and clock gating state is controlled through `adev->pg_flags`, `adev->cg_flags`, `adev->pm.pp_feature`, and multiple RLC/CP/PWR registers.
- RAS state uses `ras_gfx_subblocks`, `gfx_v9_0_ras_fields`, EDC counter register tables, UTC/ATC memory-name arrays, and the `ras_err_data` CE/UE counters.
- Diagnostic dump state is allocated in `adev->gfx.ip_dump_core` and `adev->gfx.ip_dump_compute_queues`.

## Control Flow

Initialization begins in `gfx_v9_0_early_init()`, where the driver decides whether the ASIC has graphics rings, computes the number of compute rings, installs function tables, configures RLCG register access, and requests firmware. Firmware selection is version- and platform-sensitive: Picasso AM4 can use `picasso_rlc_am4.bin`, Raven kicker can use `raven_kicker_rlc.bin`, Aldebaran SR-IOV VF can use SJT MEC firmware, and some IP versions skip separate MEC2 firmware. Firmware versions also decide whether direct wait-reg-mem register-write waits are safe.

Software initialization then builds the host-side objects. It sets MEC topology, optionally enables the cleaner shader based on firmware versions, registers CP IRQ sources, initializes RLC and MEC BOs, creates the physical GFX ring when present, creates software GFX rings and the ring muxer for MCBP, walks enabled MEC queues to create compute rings, initializes KIQ and MQD storage, computes early GPU configuration, registers RAS, allocates IP dump buffers, and exposes sysfs.

Hardware initialization programs golden registers and constants, initializes VMID SH_MEM/GDS state, sets RB/CU info, resumes RLC, and resumes CP. RLC resume stops RLC, disables clock gating, initializes CSB/save-restore/power-gating state, optionally uploads RLC firmware for legacy loading, handles LBPW per IP version, sets SPM VMID, and restarts RLC. CP resume optionally uploads PFP/CE/ME/MEC firmware, disables engines, initializes KIQ, configures and starts GFX RB0 when present, maps compute queues through KIQ, tests rings, and enables GUI idle interrupts.

Submission-time control flows through ring callbacks. GFX IB emission chooses CE or DE packet type, handles preemption metadata and GDS backup state, writes IB address/control, and lets shared helpers update emit accounting. Compute IB emission can first reset GDS max wave ID, then emits a compute indirect buffer packet. Fences use RELEASE_MEM for regular rings and WRITE_DATA/CPC interrupt status for KIQ. Pipeline sync emits partial flush events plus ACQUIRE_MEM. VM flush delegates GPU TLB flush to GMC and syncs PFP to ME for graphics.

Reset and recovery paths split by ring type. `gfx_v9_0_reset_kgq()` issues CP_VMID_RESET through KIQ, emits/waits for trail fences, clears the reset register, restores legacy pipeline state, and ends the reset helper. `gfx_v9_0_reset_kcq()` unmaps the queue through KIQ, waits under RLC safe mode for HQD inactive, restores MQD/ring state, remaps the queue, and ends reset. `gfx_v9_0_soft_reset()` derives GRBM soft-reset bits from busy status, stops RLC/CP parsing, toggles GRBM_SOFT_RESET, and delays for settle.

Shutdown disables IRQs, disables KCQ unless RAS interrupt recovery is active, handles SR-IOV special polling shutdown, optionally deinitializes KIQ registers, disables CP, and stops RLC unless an A+A reset or newer GFX9.4.2+ RLC-control condition says to skip it.

## Dependencies and Integration Points

- Register access depends on SOC15 macros, generated GC/PWR offsets and masks, RLC shadow/no-KIQ variants, doorbell writes, and GRBM/SRBM selection locks.
- Firmware and microcode parsing use `amdgpu_ucode_request()`, `amdgpu_gfx_cp_init_microcode()`, `amdgpu_gfx_rlc_init_microcode()`, PSP firmware load mode checks, and firmware header structures.
- Ring and scheduling integration depends on `amdgpu_ring_*`, `amdgpu_ib_*`, `dma_fence`, `drm_sched_fault()`, KIQ helpers, MQD allocation, and the ring muxer for software GFX rings.
- Memory management depends on reserved kernel BO creation/freeing for MEC HPD/EOP, MEC firmware copy, RLC clear-state, RLC CP table, MQDs, writeback slots, and CSA metadata.
- Platform behavior is gated by `amdgpu_ip_version()`, `adev->flags & AMD_IS_APU`, `adev->apu_flags`, `adev->asic_type`, SR-IOV checks, reset/suspend flags, PM firmware version, and GFXOFF quirks keyed by PCI IDs.
- Power/clock gating depends on RLC safe mode, `amdgpu_gfx_off_ctrl*()`, SMU/PWR registers, RLC save-restore support, `amdgpu_lbpw`, and RLC/CP firmware capability.
- RAS depends on AMDGPU RAS block registration, PSP TA RAS injection, `amdgpu_ras_is_supported()`, SOC15 RAS field helpers, indexed UTC/ATC EDC registers, and optional GFX9.4/GFX9.4.2 external RAS implementations.
- GFX9.4.2 and GFX9.4 helpers are referenced for golden registers, SQ/debug trap config, RAS, EDC GPR workarounds, and power brake behavior.

## Version-Specific Behavior

- IP versions 9.4.1 and 9.4.2 set `num_gfx_rings` to zero, so paths that require graphics rings are skipped or guarded.
- Golden register programming differs for Vega10, Vega12, Vega20, Raven/Raven2/Picasso, Renoir, Arcturus, and GFX9.4.2.
- GB address config is hardcoded for several families but read/masked from hardware for Vega20/Arcturus/Renoir/GFX9.4.2, with Atom firmware fallback for some.
- GFXOFF is disabled by PCI quirk list and by RLC firmware capability checks on Raven/Picasso-like APUs; supported APU paths set GFX PG/CP/RLC SMU handshake flags.
- Cleaner shader support is firmware-version gated and uses a different packet opcode on GFX9.4.2.
- KIQ doorbell range can be enlarged for GFX9.3.0 with sufficiently new firmware.
- GFX9.3.0 reads a SMUIO golden TSC counter directly for GPU clock; older/default paths use RLC capture or KIQ under SR-IOV runtime.

## Risks and Edge Cases

- Many register writes assume correct GRBM/SRBM selection and safe-mode sequencing; missing unlock/reset selection would affect all following register accesses.
- Several helpers contain `BUG_ON()` for alignment, unexpected register-list structure, or unsupported non-doorbell compute rings, so malformed inputs can hard-stop the kernel rather than return errors.
- Firmware version gates are critical. Older firmware disables optimized write-wait paths and may disable GFXOFF; incorrect version detection can produce hangs or power-management instability.
- `gfx_v9_0_kiq_read_clock()` allocates a writeback slot and has a subtle cleanup risk because slot index zero is only freed on the success path or when `reg_val_offs` is nonzero in the failure path.
- `gfx_v9_0_get_clockgating_state()` sets `*flags = 0` for SR-IOV VF but does not return immediately before reading registers in this chunk.
- RAS reset/query walks large SE/instance tables with GRBM selection; table size comments warn that register arrays and expected sizes must stay synchronized with workaround logic.
- `gfx_v9_0_ring_insert_nop()` emits a header packet plus generic NOP insertion; off-by-one assumptions are embedded in comments and frame-size budgeting.
- `gfx_v9_0_do_edc_gpr_workarounds()` computes IB sizes manually from register array sizes and shader blobs. A mismatch between arrays, `gpr_reg_size`, and shader requirements can overflow or underprogram the IB.
- Some compute-ring tests in CP resume call `amdgpu_ring_test_helper(ring)` without propagating failure, so compute test errors may be logged but not abort init.
- IP dump skips entirely if no GFX rings exist, even though compute queues may exist on compute-only ASICs.

## Unresolved Cross-Chunk References

- The requested range ends at line 7601 inside the ring function table region. The rest of `gfx_v9_0_ring_funcs_compute`, KIQ ring functions, `gfx_v9_0_set_ring_funcs()`, IRQ function tables, GDS init, CU bitmap helpers, and the exported `gfx_v9_0_ip_block` continue after this chunk.
- `gfx_v9_0_set_irq_funcs()`, `gfx_v9_0_set_gds_init()`, and `gfx_v9_0_set_ring_funcs()` are only forward-declared and referenced in this chunk; their concrete assignments are outside the line range.
- External helpers and tables from `gfx_v9_4.c`, `gfx_v9_4_2.c`, `clearstate_gfx9.h`, `gfx_v9_0_cleaner_shader.h`, core AMDGPU ring/GFX/RAS/GMC/NBIO/PSP code, and generated register headers are required to fully validate behavior.
- The final compute/KIQ ring function table sizes and callbacks cannot be completely described from this chunk because the compute table continues beyond line 7601.


### chunk_e8a953e6a1e8_0002 lines 7602-7916

# Chunk Research: chunk_e8a953e6a1e8_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`  
Line range: 7602-7916

## Scope

This chunk is the final registration/configuration slice of the GFX9 AMDGPU implementation. It defines operation tables for compute and KIQ rings, installs ring/IRQ/RLC/GDS function pointers and static device parameters, exposes CU active-bitmap discovery helpers, and exports the `gfx_v9_0_ip_block` descriptor.

The actual command emission, interrupt processing, reset, RLC, and IP lifecycle implementations are outside this range; this chunk mainly binds those callbacks into `struct amdgpu_device` state and computes a few static hardware capability values.

## APIs and Entry Points

- `gfx_v9_0_ring_funcs_compute`: `static const struct amdgpu_ring_funcs` for normal compute rings.
  - Identifies rings as `AMDGPU_RING_TYPE_COMPUTE`.
  - Uses compute read/write-pointer helpers.
  - Advertises 64-bit pointers and a `PACKET3_NOP` no-op packet.
  - Supplies emit sizes and callbacks for IBs, fences, pipeline sync, VM flush, GDS switch, HDP flush, register operations, memory sync, wave limit, KCQ reset, cleaner shader, and begin/end use hooks.
- `gfx_v9_0_ring_funcs_kiq`: `static const struct amdgpu_ring_funcs` for the kernel interface queue.
  - Identifies the ring as `AMDGPU_RING_TYPE_KIQ`.
  - Shares compute pointer helpers and basic register/HDP callbacks.
  - Uses the KIQ fence emitter and generic `amdgpu_ring_insert_nop`.
  - Does not provide normal IB, VM flush, pipeline sync, reset, cleaner shader, or begin/end use callbacks in this table.
- `gfx_v9_0_set_ring_funcs(struct amdgpu_device *adev)`: installs ring function tables into `adev->gfx.kiq[0].ring`, each enabled gfx ring, optional software gfx rings for MCBP, and each enabled compute ring.
- IRQ source function tables:
  - `gfx_v9_0_eop_irq_funcs`: EOP set/process callbacks.
  - `gfx_v9_0_priv_reg_irq_funcs`: privileged-register fault set/process callbacks.
  - `gfx_v9_0_bad_op_irq_funcs`: bad-opcode fault set/process callbacks.
  - `gfx_v9_0_priv_inst_irq_funcs`: privileged-instruction fault set/process callbacks.
  - `gfx_v9_0_cp_ecc_error_irq_funcs`: CP ECC-error set callback plus common `amdgpu_gfx_cp_ecc_error_irq` processor.
- `gfx_v9_0_set_irq_funcs(struct amdgpu_device *adev)`: fills the relevant `adev->gfx.*_irq` sources with `num_types` and function-table pointers.
- `gfx_v9_0_set_rlc_funcs(struct amdgpu_device *adev)`: selects `gfx_v9_0_rlc_funcs` for supported GC 9.x IP versions.
- `gfx_v9_0_set_gds_init(struct amdgpu_device *adev)`: initializes `adev->gds` sizes and compute wave limits based on GC IP version and Raven APU flags.
- `gfx_v9_0_set_user_cu_inactive_bitmap(struct amdgpu_device *adev, u32 bitmap)`: writes a user CU-disable bitmap to `mmGC_USER_SHADER_ARRAY_CONFIG` after shifting/masking it into the inactive-CU field. A zero bitmap is a no-op.
- `gfx_v9_0_get_cu_active_bitmap(struct amdgpu_device *adev)`: reads hardware and user inactive-CU masks, combines them, converts inactive bits to active bits, and limits the result to `max_cu_per_sh`.
- `gfx_v9_0_get_cu_info(struct amdgpu_device *adev, struct amdgpu_cu_info *cu_info)`: enumerates active CUs per shader engine/shader array, fills CU bitmap fields, counts total active CUs, builds `ao_cu_mask`, and records `NUM_SIMD_PER_CU`.
- `gfx_v9_0_ip_block`: exported `const struct amdgpu_ip_block_version` for the GFX IP block with type `AMD_IP_BLOCK_TYPE_GFX`, version `9.0.0`, and `gfx_v9_0_ip_funcs`.

## Control Flow

Ring function installation:

1. `gfx_v9_0_early_init()` in an earlier chunk sets `adev->gfx.num_gfx_rings`, `adev->gfx.num_compute_rings`, and related GFX state.
2. It calls `gfx_v9_0_set_ring_funcs()`.
3. The KIQ ring always receives `gfx_v9_0_ring_funcs_kiq`.
4. Each configured hardware gfx ring receives `gfx_v9_0_ring_funcs_gfx`, defined just before this range.
5. If MCBP is enabled and at least one gfx ring exists, each software gfx ring receives `gfx_v9_0_sw_ring_funcs_gfx`, also defined before this range.
6. Each configured compute ring receives `gfx_v9_0_ring_funcs_compute`.

IRQ setup flow:

1. `gfx_v9_0_set_irq_funcs()` is called during early init.
2. It assigns the CP EOP IRQ source `AMDGPU_CP_IRQ_LAST` types, reflecting the many gfx/compute EOP interrupt type IDs handled by the earlier EOP dispatcher.
3. Privileged-register, bad-opcode, and privileged-instruction fault sources each expose one type.
4. CP ECC exposes two types, documented inline as C5 ECC error and C9 FUE error.
5. Later IRQ registration/enable paths call each source's `.set` callback to program registers and `.process` callback when IV entries arrive.

RLC/GDS setup flow:

1. `gfx_v9_0_set_rlc_funcs()` switches on `amdgpu_ip_version(adev, GC_HWIP, 0)`.
2. Recognized GFX9 versions assign `adev->gfx.rlc.funcs = &gfx_v9_0_rlc_funcs`.
3. Unknown versions leave the RLC function pointer unchanged.
4. `gfx_v9_0_set_gds_init()` performs two independent version switches:
   - The first sets `adev->gds.gds_size`.
   - The second sets `adev->gds.gds_compute_max_wave_id`.
5. It then assigns common `gws_size = 64` and `oa_size = 16` for all versions.

CU information discovery:

1. `gfx_v9_0_get_cu_info()` validates `adev` and `cu_info`.
2. It rejects layouts where `max_shader_engines * max_sh_per_se > 16`, because the destination bitmap arrays are fixed at 4x4 compatibility storage.
3. It obtains per-SE/SH disable masks through `amdgpu_gfx_parse_disable_cu()`.
4. Under `adev->grbm_idx_mutex`, it iterates all shader engines and shader arrays.
5. For each SE/SH, it selects the target instance with `amdgpu_gfx_select_se_sh()`.
6. It applies any requested user inactive-CU mask through `gfx_v9_0_set_user_cu_inactive_bitmap()`.
7. It reads the active CU bitmap with `gfx_v9_0_get_cu_active_bitmap()`.
8. It stores the bitmap into `cu_info->bitmap[0][i % 4][j + i / 4]`, remapping 8x1 Arcturus-style layouts into the legacy 4x4 representation.
9. It counts active bits up to `max_cu_per_sh`, builds an always-on bitmap, accumulates `active_cu_number`, and contributes to `ao_cu_mask` only for `i < 2 && j < 2`.
10. After enumeration, it restores broadcast SE/SH selection with all-ones selectors and releases the mutex.
11. It publishes total CU count, always-on CU mask, and SIMD-per-CU count in `cu_info`.

## State and Data

Device state written in this chunk:

- `adev->gfx.kiq[0].ring.funcs`: KIQ ring operation table.
- `adev->gfx.gfx_ring[i].funcs`: hardware graphics ring operation table.
- `adev->gfx.sw_gfx_ring[i].funcs`: software graphics ring operation table, only when `adev->gfx.mcbp` and gfx rings are present.
- `adev->gfx.compute_ring[i].funcs`: compute ring operation table.
- `adev->gfx.eop_irq`, `priv_reg_irq`, `bad_op_irq`, `priv_inst_irq`, and `cp_ecc_error_irq`: IRQ type counts and callback tables.
- `adev->gfx.rlc.funcs`: RLC callback table for recognized GC 9.x versions.
- `adev->gds.gds_size`, `gds_compute_max_wave_id`, `gws_size`, and `oa_size`: GDS/GWS/OA capability values.
- `mmGC_USER_SHADER_ARRAY_CONFIG`: hardware register written by `gfx_v9_0_set_user_cu_inactive_bitmap()` when a nonzero disable bitmap is present.
- `cu_info->bitmap`, `cu_info->ao_cu_bitmap`, `cu_info->number`, `cu_info->ao_cu_mask`, and `cu_info->simd_per_cu`: CU topology/capability result fields.

Important static data created here:

- Two `struct amdgpu_ring_funcs` instances for compute and KIQ rings.
- Five `struct amdgpu_irq_src_funcs` instances for CP/GFX interrupt sources.
- The public `gfx_v9_0_ip_block` descriptor.

Hardware/IP version policy visible here:

- GDS sizes:
  - `9.0.1`, `9.2.1`, `9.4.0`: `0x10000`.
  - `9.2.2`, `9.1.0`, `9.4.1`: `0x1000`.
  - `9.4.2`: `0`, because Aldebaran removed GDS internal memory and only supports GWS-style kernel opcodes.
  - default: `0x10000`.
- GDS compute max wave IDs:
  - `9.0.1`, `9.4.0`: `0x7ff`.
  - `9.2.1`: `0x27f`.
  - `9.2.2`, `9.1.0`: Raven2 uses `0x77`; Raven1/default Raven uses `0x15f`.
  - `9.4.1`: `0xfff`.
  - `9.4.2`: `0`.
  - default: `0x7ff`.

## Dependencies

AMDGPU framework types and interfaces:

- `struct amdgpu_device`, especially `adev->gfx`, `adev->gds`, `adev->apu_flags`, `adev->gfx.config`, and `adev->grbm_idx_mutex`.
- `struct amdgpu_ring_funcs` from the ring framework; this chunk fills its operation callback slots and emit-size fields.
- `struct amdgpu_irq_src_funcs` and `struct amdgpu_irq_src`; this chunk supplies IRQ callback tables.
- `struct amdgpu_cu_info`; this chunk fills its fixed-size bitmap and count fields.
- `struct amdgpu_ip_block_version`; `gfx_v9_0_ip_block` is consumed by the IP block registration/lifecycle layer.

Register and hardware helper dependencies:

- `PACKET3()` and `PACKET3_NOP` for ring no-op packets.
- `SOC15_FLUSH_GPU_TLB_NUM_WREG` and `SOC15_FLUSH_GPU_TLB_NUM_REG_WAIT` for ring frame-size budgeting.
- `RREG32_SOC15()`, `WREG32_SOC15()`, `mmCC_GC_SHADER_ARRAY_CONFIG`, `mmGC_USER_SHADER_ARRAY_CONFIG`, and the `*_INACTIVE_CUS_*` masks/shifts for CU active/inactive bitmap handling.
- `amdgpu_ip_version()`, `GC_HWIP`, and `IP_VERSION()` for ASIC/IP routing.
- `amdgpu_gfx_create_bitmask()`, `amdgpu_gfx_parse_disable_cu()`, and `amdgpu_gfx_select_se_sh()` for CU topology discovery.
- `mutex_lock()`/`mutex_unlock()` around GRBM index selection.

Internal callbacks referenced but defined outside this range:

- Compute/KIQ ring callbacks: `gfx_v9_0_ring_get_rptr_compute`, `gfx_v9_0_ring_get_wptr_compute`, `gfx_v9_0_ring_set_wptr_compute`, `gfx_v9_0_ring_emit_ib_compute`, `gfx_v9_0_ring_emit_fence`, `gfx_v9_0_ring_emit_fence_kiq`, `gfx_v9_0_ring_emit_pipeline_sync`, `gfx_v9_0_ring_emit_vm_flush`, `gfx_v9_0_ring_emit_gds_switch`, `gfx_v9_0_ring_emit_hdp_flush`, `gfx_v9_0_ring_test_ring`, `gfx_v9_0_ring_test_ib`, `gfx_v9_ring_insert_nop`, `gfx_v9_0_ring_emit_wreg`, `gfx_v9_0_ring_emit_rreg`, `gfx_v9_0_ring_emit_reg_wait`, `gfx_v9_0_ring_emit_reg_write_reg_wait`, `gfx_v9_0_emit_mem_sync`, `gfx_v9_0_emit_wave_limit`, `gfx_v9_0_reset_kcq`, `gfx_v9_0_ring_emit_cleaner_shader`, `gfx_v9_0_ring_begin_use_compute`, and `gfx_v9_0_ring_end_use_compute`.
- Generic ring helpers: `amdgpu_ring_generic_pad_ib` and `amdgpu_ring_insert_nop`.
- Graphics ring tables: `gfx_v9_0_ring_funcs_gfx` and `gfx_v9_0_sw_ring_funcs_gfx`, defined immediately before the requested range.
- IRQ callbacks: `gfx_v9_0_set_eop_interrupt_state`, `gfx_v9_0_eop_irq`, `gfx_v9_0_set_priv_reg_fault_state`, `gfx_v9_0_priv_reg_irq`, `gfx_v9_0_set_bad_op_fault_state`, `gfx_v9_0_bad_op_irq`, `gfx_v9_0_set_priv_inst_fault_state`, `gfx_v9_0_priv_inst_irq`, `gfx_v9_0_set_cp_ecc_error_state`, and `amdgpu_gfx_cp_ecc_error_irq`.
- `gfx_v9_0_rlc_funcs`, defined earlier in this file.
- `gfx_v9_0_ip_funcs`, defined earlier and referenced by the exported IP block descriptor.

## Risks and Edge Cases

- `gfx_v9_0_set_ring_funcs()` assumes `adev->gfx.num_gfx_rings`, `num_compute_rings`, and ring arrays were already initialized and bounded by earlier setup. It performs no local range checking.
- The compute ring `emit_frame_size` is hand-maintained as a sum of callback packet sizes. If any referenced emitter changes its command length without updating this constant, command submission can under-reserve ring space.
- The KIQ ring table advertises `emit_ib_size = 7` but does not set `.emit_ib`; correctness depends on generic KIQ paths not trying to submit IBs through this table or using separate KIQ PM4 operations.
- `gfx_v9_0_set_rlc_funcs()` silently leaves `adev->gfx.rlc.funcs` unchanged for unknown IP versions. If a new GC 9.x variant needs RLC operations but is omitted from the switch, later RLC callers may hit a null or stale function table.
- GDS policy is hard-coded by IP version. Unknown devices fall back to large Vega-like defaults, which may be wrong for future or unusual GFX9 derivatives.
- `gfx_v9_0_set_user_cu_inactive_bitmap()` returns without writing when `bitmap == 0`. During `gfx_v9_0_get_cu_info()`, that means a previously written `GC_USER_SHADER_ARRAY_CONFIG` value is not explicitly cleared for SE/SH entries whose parsed disable mask is zero. Correctness depends on reset/default register state or on selection/register semantics outside this chunk.
- `gfx_v9_0_get_cu_info()` rejects SE/SH products above 16, matching the fixed 4x4 arrays, but it does not separately validate that `j + i / 4` remains under 4. Current GFX9 layouts called out in the comments fit; future wider layouts would need review.
- `ao_cu_mask` only accumulates `i < 2 && j < 2`. Larger layouts still populate `ao_cu_bitmap`, but the compact mask intentionally covers only the legacy subset.
- CU active bit counting loops over `max_cu_per_sh` with a `u32 mask`; values above 32 would overflow the mask. Current hardware assumptions keep this within range, but the function does not enforce it locally.
- The GRBM SE/SH selector is restored after the loop, but there is no local unwind path between `mutex_lock()` and restore. The current in-loop helpers used here do not return errors, so this is acceptable for the visible code.
- IRQ `num_types` values must match the ranges expected by the IRQ core and the earlier set/process callbacks. A mismatch could expose unsupported type IDs or hide valid ones.

## Unresolved Cross-Chunk References

- The exact lifecycle that calls `gfx_v9_0_set_ring_funcs()`, `gfx_v9_0_set_irq_funcs()`, `gfx_v9_0_set_gds_init()`, and `gfx_v9_0_set_rlc_funcs()` is in `gfx_v9_0_early_init()` earlier in the file.
- The actual command streams emitted by all ring callbacks are defined earlier and determine whether the hand-coded `emit_frame_size` and `emit_ib_size` constants are correct.
- KIQ PM4 behavior is configured by `gfx_v9_0_set_kiq_pm4_funcs()` and `gfx_v9_0_kiq_pm4_funcs` earlier in the file; this chunk only binds the KIQ ring callback table.
- The graphics ring and software graphics ring function tables are immediately before this range, so complete ring behavior requires merging with the prior chunk.
- IRQ set/process semantics are defined earlier around the EOP, privileged fault, bad-op, privileged instruction, and CP ECC handlers.
- `gfx_v9_0_rlc_funcs` and the RLC safe-mode/register-access implementation live earlier and determine what setting `adev->gfx.rlc.funcs` enables.
- CU topology inputs such as `adev->gfx.config.max_shader_engines`, `max_sh_per_se`, `max_cu_per_sh`, and parsed disable masks are initialized outside this chunk.
- Consumers of `gfx_v9_0_ip_block` and `gfx_v9_0_ip_funcs` are outside this line range in the AMDGPU IP block framework and earlier file definitions.

