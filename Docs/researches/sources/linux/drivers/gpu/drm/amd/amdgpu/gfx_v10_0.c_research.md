# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3904df774fdb_0001: lines 1-3707
- chunk_8d9e9e647195_0002: lines 3708-10239

## Synthesized Findings

### chunk_3904df774fdb_0001 lines 1-3707

# Chunk Research: chunk_3904df774fdb_0001

Source: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
Line range: 1-3707

## Scope And Role

This chunk is the opening data-definition region for the AMDGPU GFX v10 hardware IP implementation. It declares firmware dependencies, local register address aliases, static register dump lists, many ASIC-specific golden register tables, two shared configuration macros, and forward declarations for later functions. Almost all executable behavior is deferred to later chunks; the visible runtime effect here is through static data consumed by initialization, diagnostics, register dumps, and ASIC-specific setup code that appears after line 3707.

## APIs And Symbols

- Firmware module declarations cover CE, PFP, ME, MEC, MEC2, and RLC firmware for Navi10, Navi12, Navi14, Sienna Cichlid, Navy Flounder, Vangogh, Dimgrey Cavefish, Beige Goby, Yellow Carp, Cyan Skillfish, GC 10.3.6, and GC 10.3.7 families. These `MODULE_FIRMWARE()` entries expose required firmware names to the kernel firmware loader and packaging tools.
- Local register constants define missing or ASIC-specific GC/SMUIO register offsets and masks, including Sienna Cichlid/Vangogh/Cyan Skillfish/GC 10.3.6 variants, hypervisor CP microcode access registers, PSP debug override bits, shader-array disable masks, and power/throttle/spare interrupt registers.
- `gc_reg_list_10_1[]` lists core GC diagnostic registers such as GRBM status, CP stalled/busy/status/error registers, ring buffer pointers, IB state, UTCL/protection-fault status, RLC state, CP header dump, and per-SE status registers.
- `gc_cp_reg_list_10[]` lists compute HQD register state plus repeated `mmCP_MEC_ME1_HEADER_DUMP` entries, likely for sequential reads of a header dump window in later dump loops.
- `gc_gfx_queue_reg_list_10[]` lists graphics HQD/MQD/ring write-pointer state plus repeated CE/PFP/ME header dump entries for graphics queue diagnostics.
- `golden_settings_gc_*[]` tables are `struct soc15_reg_golden` arrays holding masked register writes for different GC versions and ASIC variants. Empty placeholder tables are present for some bring-up paths.
- `DEFAULT_SH_MEM_CONFIG` defines the default shader memory configuration: 64-bit addressing, unaligned access, retry-all mode, and initial instruction prefetch value `3`.
- `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` is a temporary hard-coded GB address config golden value with a TODO noting the official golden setting is pending.
- Forward declarations at lines 3677-3707 introduce later local functions for ring/IRQ/GDS/RLC/MQD setup, CU/WGP info, clock counter reads, SE/SH selection, RLC autoload, ring metadata emission, disabled SA/PBB/power brake handling, TLB invalidation, SPM VMID update, power gating, and the start of `gfx10_kiq_set_resources()`.

## Control Flow

No complete executable function body is contained in lines 1-3707. Control flow is table-driven and deferred:

- Kernel module load and firmware lookup use the `MODULE_FIRMWARE()` declarations indirectly through the module metadata.
- Later initialization code selects one or more golden setting arrays according to `adev->ip_versions[GC_HWIP][0]` and ASIC type, then applies each entry as a masked register write.
- Later SPM initialization uses the RLC SPM golden tables, which include ordered writes to `mmGRBM_GFX_INDEX` around indirect RLC SPM address/data registers. The order is semantically significant because it selects shader engine or broadcast scope before programming SPM delays/skews.
- Later diagnostic allocation and dump code uses the three `amdgpu_hwip_reg_entry` arrays to size buffers, print symbolic register names, and read register offsets. Repeated header-dump entries appear intentional because the consumers can read the same register repeatedly to drain sequential dump state.
- The chunk ends at line 3707 with only the signature of `gfx10_kiq_set_resources()`. Its body starts on line 3708 and belongs to the next chunk, so the first real local command-emission control flow is cross-chunk.

## State And Data

- Persistent static state is limited to read-only arrays and macros. There are no mutable file-scope variables in this chunk.
- The register lists model snapshot/debug state for GC, compute queues, and graphics queues. Later code treats these arrays as authoritative counts via `ARRAY_SIZE()`, so additions or deletions affect memory allocation and diagnostic iteration.
- The golden tables encode hardware state programming for clock gating, steering, cache, shader, tiling, performance counter, binner, RLC SPM, and protection/control registers. Masks and values determine which register bits are modified during initialization.
- Several RLC SPM tables repeatedly write `mmGRBM_GFX_INDEX` before SPM address/data operations, indicating implicit hardware state in the selected SE/SH broadcast target.
- Empty golden tables such as `golden_settings_gc_10_0_nv10[]`, `golden_settings_gc_10_1_nv14[]`, `golden_settings_gc_10_1_2_nv12[]`, and `golden_settings_gc_10_3_sienna_cichlid[]` preserve per-ASIC selection hooks even when no entries are currently applied.
- `DEFAULT_SH_MEM_CONFIG` and `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` are not state themselves, but later writes use them to program hardware register state.

## Dependencies

- Linux headers provide delay, kernel, firmware, module, and PCI support.
- AMDGPU internal headers provide device/ring/GFX/PSP structures, SOC15 register helpers, ASIC identifiers, register offsets/masks, firmware structures, cleaner shader data, and NBIO declarations.
- Register table macros depend on `SOC15_REG_ENTRY_STR` and `SOC15_REG_GOLDEN_VALUE`; consumers depend on `SOC15_REG_ENTRY_OFFSET`, `ARRAY_SIZE`, and SOC15 read/write helpers in later code.
- Register names and bit shifts/masks are mostly generated headers under `gc/`, `smuio/`, and `ivsrcid/gfx/`, with local overrides for addresses or masks not supplied by those headers.
- Forward declarations depend on `struct amdgpu_device`, `struct amdgpu_ring`, `struct amdgpu_ip_block`, `struct amdgpu_cu_info`, kernel integer typedefs, and AMD power-gating enums from included headers.

## Visible Cross-Chunk Consumers

Search results outside this chunk show these later consumers:

- RLC SPM golden tables are consumed by `gfx_v10_0_init_spm_golden_registers()` after line 3892.
- Main golden setting tables are consumed by `gfx_v10_0_init_golden_registers()` after line 3915.
- `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` is consumed later during GPU early initialization or address config setup.
- `gc_reg_list_10_1[]`, `gc_cp_reg_list_10[]`, and `gc_gfx_queue_reg_list_10[]` are consumed by later IP dump allocation, register dump printing, and register capture paths.
- `DEFAULT_SH_MEM_CONFIG` is consumed later by compute/GDS or constants initialization paths that write `mmSH_MEM_CONFIG`.
- All forward declarations in lines 3677-3707 require definitions in later chunks; this chunk only establishes prototypes.

## Risks And Edge Cases

- Hardware bring-up data is brittle: a wrong mask/value in a golden table can cause hangs, broken clock gating, bad steering, incorrect cache behavior, or performance/debug regressions. Comments explicitly note GPU hang fixes tied to `mmLDS_CONFIG` entries for Navy Flounder and Vangogh.
- Ordered RLC SPM writes are easy to break if sorted or deduplicated mechanically; repeated `mmGRBM_GFX_INDEX` writes and repeated indirect address/data writes encode hardware sequencing.
- Repeated header dump entries in diagnostic arrays may look redundant but likely rely on register side effects or indexed dump windows. Deduplicating them would reduce captured diagnostic data.
- Empty placeholder golden tables can hide missing bring-up programming if later ASIC-selection code assumes a non-empty array is sufficient coverage.
- Local register aliases for Sienna Cichlid, Vangogh, Cyan Skillfish, and GC 10.3.x bypass generated headers; incorrect offsets or base indices would silently target wrong registers.
- The TODO around `CYAN_SKILLFISH_GB_ADDR_CONFIG_GOLDEN` marks an unresolved hardware-setting source of truth. Later code using this value inherits that uncertainty.
- The chunk boundary cuts `gfx10_kiq_set_resources()` between signature and body. Any per-file merge must reconcile the function body from the next chunk before summarizing KIQ packet emission behavior.

## Unresolved Cross-Chunk References

- Definitions and call sites for all forward-declared functions at lines 3677-3707 are outside this chunk.
- The exact ASIC switch logic that chooses each golden table is outside this chunk.
- The firmware loading path that maps `MODULE_FIRMWARE()` names to `adev->gfx.*_fw` blobs is outside this chunk.
- The semantics of `SOC15_REG_GOLDEN_VALUE`, `SOC15_REG_ENTRY_STR`, register read/write helpers, and packet emission helpers come from included headers and later code, not this chunk.
- The body of `gfx10_kiq_set_resources()` starts at line 3708, immediately after the requested range.


### chunk_8d9e9e647195_0002 lines 3708-10239

# Chunk Research: chunk_8d9e9e647195_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
Line range: 3708-10239

## Scope And Role

This chunk is the implementation body and public IP-block wiring for AMDGPU GFX v10.0. It starts inside `gfx10_kiq_set_resources()` and then defines most of the GFX10 runtime operations: KIQ PM4 helpers, firmware and microcode loading, RLC clear-state and autoload flows, graphics/compute ring initialization, MQD initialization, hardware init/fini/resume/suspend, reset, clock/power gating, ring packet emission, interrupt handling, IP dump support, CU/WGP discovery, and the final `gfx_v10_0_ip_block` descriptor.

The chunk depends heavily on tables and forward declarations immediately before line 3708, including golden register tables, register dump lists, and cleaner shader data. It also exposes the main function tables consumed by the AMDGPU IP framework: `amd_ip_funcs`, `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, `amdgpu_rlc_funcs`, MQD callbacks, and KIQ PM4 callbacks.

## APIs And Entry Points

Primary lifecycle entry points wired into `gfx_v10_0_ip_funcs` are `gfx_v10_0_early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, `suspend`, `resume`, `is_idle`, `wait_for_idle`, `soft_reset`, `set_clockgating_state`, `set_powergating_state`, `get_clockgating_state`, `gfx_v10_ip_dump`, and `gfx_v10_ip_print`. The exported IP block at the end names the block `AMD_IP_BLOCK_TYPE_GFX` major 10 minor 0.

Ring-facing APIs are supplied through `gfx_v10_0_ring_funcs_gfx`, `gfx_v10_0_ring_funcs_compute`, and `gfx_v10_0_ring_funcs_kiq`. They provide read/write pointer access, IB emission, fence emission, VM flush, GDS switch, HDP flush, register read/write/wait packets, NOP insertion, tests, per-queue reset, cleaner shader emission, and begin/end-use hooks for profiling/isolation.

Firmware and hardware setup APIs include `gfx_v10_0_init_microcode`, `gfx_v10_0_rlc_resume`, direct CP firmware loaders for PFP/CE/ME/MEC, RLC backdoor autoload buffer/copy/cache programming helpers, `gfx_v10_0_cp_resume`, `gfx_v10_0_cp_gfx_resume`, `gfx_v10_0_kcq_resume`, and `gfx_v10_0_kiq_resume`.

Interrupt APIs are configured by `gfx_v10_0_set_irq_funcs`: EOP, KIQ generic interrupt, privileged register fault, bad opcode, and privileged instruction fault. IRQ processors route fence completion or scheduler faults based on `amdgpu_iv_entry::ring_id`.

## Control Flow

Early initialization installs function tables, determines graphics and compute ring counts from `amdgpu_ip_version`, initializes KIQ PM4/ring/IRQ/GDS/RLC/MQD callbacks, sets RLCG register access control, and requests firmware. Software initialization then sets queue topology, enables cleaner shader support based on firmware versions and IP version, registers IRQ IDs, initializes RLC/MEC BOs, creates gfx and compute rings, initializes KIQ and MQD BOs, optionally allocates the RLC autoload buffer, calculates early GPU config, allocates dump storage, and creates sysfs nodes.

Hardware initialization programs golden registers, initializes the cleaner shader, loads SMU firmware for direct firmware loading, disables GPA mode, installs GRBM CAM remaps if needed, initializes constants and VMID/GDS state, resumes RLC, applies TCP harvesting for Navi1x, resumes CP, and applies GFX10.3 PBB/power-brake programming. CP resume conditionally loads direct firmware, brings up KIQ and KCQ, resumes normal or async gfx rings, and ring-tests every gfx and compute ring.

RLC resume has two major paths. PSP autoload waits for completion, initializes CSB, updates SPM VMID, and enables SRM outside SR-IOV. Direct/backdoor paths stop RLC, disable RLC clock/power gating registers, load RLC firmware directly or enable backdoor autoload, initialize CSB, update SPM VMID, start RLC, and then wait for autoload completion when needed. Backdoor autoload parses the PSP RLC TOC, allocates a combined firmware BO, copies TOC/GFX/SDMA ucode into TOC-defined offsets, points RLC bootload registers at the RLC payload, and then configures CP instruction-cache bases after bootload completes.

Ring command control flow is packet-oriented. IB emission writes PM4 indirect-buffer packets with VMID and preemption metadata as needed; fences use `RELEASE_MEM` or KIQ `WRITE_DATA`; pipeline sync and register waits use `WAIT_REG_MEM`; VM flush delegates to GMC TLB flush emission and syncs PFP to ME for gfx; GDS switches write GDS/GWS/OA VMID registers through packets. Per-queue preemption and reset use the KIQ ring under `kiq->ring_lock` to unmap/map queues and then poll hardware or fences.

## State And Invariants

Important persistent state is stored under `adev->gfx`: firmware pointers and versions, `cp_fw_write_wait`, cleaner shader flags and BOs, RLC BOs and function tables, MEC HPD/EOP and firmware BOs, ring arrays, MQD backups, IP dump buffers, `gfx_current_status`, CU info, config fields, and supported reset masks. `adev->gds` is initialized here with GDS/GWS/OA sizes and `gds_compute_max_wave_id`.

Queue topology varies by IP version. Navi1x-style IPs use one ME pipe and two MECs with four pipes and eight queues per pipe; GFX10.3-style IPs use one ME with two pipes and two queues per pipe, and MECs with four queues per pipe. Only one kernel graphics queue per pipe is enabled by `num_queue_per_pipe = 1`, while compute rings are allocated horizontally across MEC pipes.

Hardware register access is guarded by `srbm_mutex` when selecting ME/pipe/queue/VMID through `nv_grbm_select`, and by `grbm_idx_mutex` when selecting SE/SA/instance through `GRBM_GFX_INDEX`. RLC safe mode wraps queue reset, clock gating changes, and power gating changes where required.

MQD initialization must match ring type. Graphics MQDs program gfx HQD base, rptr/wptr poll addresses, queue priority, quantum, doorbell control, and active state. Compute/KIQ MQDs set headers, EOP base/control, PQ doorbell, MQD base/control, PQ base/control, persistent state, IB control, priorities, and active state. Backup copies are used on reset/suspend restore paths.

## Dependencies

This chunk depends on AMDGPU core APIs for BO allocation/freeing, ring allocation/commit/testing, IB allocation/scheduling, firmware requests, ucode parsing, IRQ registration, sysfs, workqueues, fences, scheduler faults, soft reset masks, GFX OFF control, GDS metadata, and GPUVM/TLB flush emission.

It uses register access macros and generated register definitions extensively: `RREG32*`, `WREG32*`, `WDOORBELL64`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`, plus many `mm*`, `ix*`, and field-mask symbols for GC, SMUIO, CPC/CPG, RLC, SQ, GRBM, GDS, and CP registers.

Firmware parsing depends on `gfx_firmware_header_v1_0`, `rlc_firmware_header_v2_0`, `sdma_firmware_header_v1_0`, `RLC_TABLE_OF_CONTENT`, and `FIRMWARE_ID` layout. Direct loading assumes firmware data has already been requested into `adev->gfx.*_fw` and, for MEC, copied to `adev->gfx.mec.mec_fw_gpu_addr` by `gfx_v10_0_mec_init`.

Cross-subsystem dependencies include PSP autoload state (`adev->psp.autoload_supported`, `adev->psp.toc`), PM/SMU loading (`amdgpu_pm_load_smu_firmware`), SDMA firmware for RLC backdoor autoload, NBIO HDP flush offsets, KFD VMID boundaries, SR-IOV mode helpers, and ASIC/IP-version-specific helpers for GFX10.3 disabled SA, PBB mode, and power-brake programming.

## Risks And Edge Cases

The chunk begins inside `gfx10_kiq_set_resources`, so its function signature and initial setup are only partly visible. Any review of packet sizing must include the preceding lines and the PM4 callback table sizes to ensure emitted dword counts match allocations.

Many paths poll hardware for `adev->usec_timeout` or fixed 50 ms loops and then return `-ETIMEDOUT`, `-EINVAL`, or only log errors. Timeout behavior is central to firmware loading, RLC autoload, HQD deactivate, CP halt/unhalt, instruction-cache invalidation, ring tests, and IB preemption.

Several code paths are IP-version-specific and use alternate register names for GFX10.3 or special handling for Navi12, Cyan Skillfish, Vangogh, SR-IOV VFs, PSP autoload, direct firmware loading, and RLC backdoor autoload. Adding a new GFX10 variant requires auditing every version switch in this chunk, not only the lifecycle functions.

Doorbell and queue reset logic is sensitive. Graphics ring 0/1 doorbell ranges can override each other, KIQ protects map/unmap operations with a spinlock, and reset code must restore MQDs and clear wptr/ring state before remapping. Compute rings without doorbells intentionally hit `BUG()`, and several alignment violations also use `BUG_ON`.

Backdoor autoload uses a file-scope `rlc_autoload_info` array populated from the PSP TOC. The parser mutates CP/MES TOC offsets for 4 KB alignment and assumes TOC entries are valid, ordered enough for the total-size heuristic, and sized consistently with firmware payloads. Bad TOC metadata can produce truncated copies or undersized BO allocation.

IRQ routing assumes ring IDs map cleanly to `me_id`, `pipe_id`, and `queue_id`. EOP interrupts for MEC2 are accepted in the type switch, but `gfx_v10_0_set_compute_eop_interrupt_state` only programs ME1 because amdgpu controls only the first MEC; other pipe interrupt ownership is left to amdkfd.

The RLCG access-range hook currently calls `gfx_v10_0_check_rlcg_range` with `NULL, 0`, so it always returns false. This may be deliberate placeholder behavior for SR-IOV, but the unresolved register list source is outside this chunk.

## Unresolved Cross-Chunk References

The chunk references register dump lists, golden register arrays, cleaner shader byte arrays, clear-state data (`gfx10_cs_data`), constants, prototypes, and many packet macros declared before line 3708 or in included headers. The first lines of `gfx10_kiq_set_resources()` are also outside this chunk.

The definitions of AMDGPU core helpers such as `amdgpu_ring_init`, `amdgpu_gfx_kiq_init`, `amdgpu_gfx_mqd_sw_init`, `amdgpu_gfx_rlc_init_csb`, `amdgpu_gfx_enable_kcq`, `amdgpu_gmc_emit_flush_gpu_tlb`, and `amdgpu_gfx_profile_*` are outside this source range.

ASIC-specific data and behavior for IP versions, register field names, firmware headers, and PM4 packet encodings come from generated headers and other driver files. The actual firmware binaries and PSP TOC contents are runtime inputs and cannot be validated from this chunk alone.

The final `gfx_v10_0_ip_block` is consumed by AMDGPU's IP discovery/registration code outside this file. The call order, power-management sequencing, and interaction with KFD/SDMA/PSP/SMU are determined by that wider driver framework.

