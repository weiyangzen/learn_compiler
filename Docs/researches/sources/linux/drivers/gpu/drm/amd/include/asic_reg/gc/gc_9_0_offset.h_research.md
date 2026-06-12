# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4b712ef8fbe7_0001: lines 1-2510
- chunk_b2d3592fb50f_0002: lines 2511-4984
- chunk_9067f894fa34_0003: lines 4985-7279

## Synthesized Findings

### chunk_4b712ef8fbe7_0001 lines 1-2510

# Chunk Research: chunk_4b712ef8fbe7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 1-2510

## Scope

This chunk is the opening slice of the generated GFX9/GC 9.0 register-offset header. It contains the AMD MIT-style license, opens the `_gc_9_0_OFFSET_HEADER` include guard, defines three top-level SQ debug-status offsets, and then defines GC register-offset constants grouped by generated `addressBlock` comments.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover GRBM, command processor decode registers, primitive assembler/VGT/PA registers, shader queue/SQC registers, shader SPI/SX/TA/TD/TCP registers, GDS, render backend/color/depth/tile-mode registers, EA/RMI, ATC/VM L2 and VM context registers, texture/cache registers, shader context/user-data registers, compute dispatch state, and the beginning of CP GFXDEC. The chunk ends inside the `gc_cppdec` block after `mmCP_ME2_PIPE0_INT_CNTL_BASE_IDX`; later CP interrupt/status definitions continue outside the requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants hold generated register offsets, for example `mmGRBM_CNTL 0x0000`, `mmSQ_CONFIG 0x0300`, `mmVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32 0x08eb`, `mmSPI_SHADER_PGM_RSRC1_PS 0x0c0a`, and `mmCP_RB0_BASE 0x1040`.
- `mm<REGISTER>_BASE_IDX` constants select the segment in `adev->reg_offset[...]` used by SOC15 register-address helpers. In this chunk every visible `*_BASE_IDX` value is `0`.
- Lines 1-2510 contain 2,420 `#define` directives including the include guard. Excluding the guard, there are 1,210 offset-style macros and 1,209 visible `*_BASE_IDX` macros.
- `mmCP_CPF_DEBUG` at line 2496 is the only visible offset-style macro in this range without a matching `mmCP_CPF_DEBUG_BASE_IDX`; a full-file check shows no matching base-index macro elsewhere in this header.
- Several symbolic names intentionally share an offset. Examples include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR`, many SQ instruction-format/debug views at `0x037f`, SQ thread-trace word views at `0x03b0`/`0x03b1`, and CP ring aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`.

Major visible register families include:

- GRBM/global graphics block management: status, soft reset, clock gating, trap, error, RSMU, scratch, and per-shader-engine status registers.
- CP front-end/status decode: CPC/CPF/ME/MEC status, stalls, ring read pointers, queue thresholds, command index/data, ROQ/STQ/MEQ/CE queue state, and interrupt debug registers.
- PA/VGT/WD/IA setup: primitive configuration, vertex/DMA/FIFO status, UTCL1 controls, binning controls, scanner/clipper controls, and tile steering.
- SQ/SQC: shader queue configuration, memory bases/configuration, UTCL1 controls, timestamp/cmd registers, indirect index/data, instruction-format debug aliases, thread-trace word aliases, buffer/image/sampler resource words, scratch words, SQC cache controls, EDC counters, and load-balance counters.
- Shader/SPI/TA/TD/TCP blocks: SPI wave lifetime, shader-array/CU controls, trap screen addresses, shader IO/debug/EDC state, texture address/data/cache status and EDC counters.
- GDS and render backend: GDS protection/status/EDC controls, DB/CB controls, GB address/tile/macrotile mode tables, backend disable/redundancy, DCC config, and related user-visible RB masks.
- Memory/VM: RMI controls/status, ATC L2 cache controls/status/EDC, VM L2 protection/fault/identity aperture registers, VM context 0-15 controls, invalidation request/ack/address range registers, page-table base/start/end registers, shared VM apertures, AGP/frame-buffer location registers, and system aperture/default-address controls.
- TC/TCC/TCA: cache control/status, invalidation/status, banking/hash/index, probe/debug, EDC, and memory power controls.
- Shader context state: SPI shader program/user-data registers for PS, VS, GS/ES, HS/LS, common user data, program resource registers, and shader program address high/low pairs.
- Compute and CP GFXDEC: compute dispatch dimensions, starts, thread counts, scratch/resource state, static thread management, dispatch tba/tma, AQL/DFY/debug controls, ring buffer base/control/read/write pointers, doorbell ranges, interrupt status/control, VMID, ECC, power, and CP pipe interrupt controls.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data used by C code through SOC15 register-access helpers.

The typical consuming flow is:

1. A GFX9 source file includes `gc/gc_9_0_offset.h` and the matching `gc/gc_9_0_sh_mask.h`.
2. Code passes a symbolic register macro to helpers such as `SOC15_REG_OFFSET(GC, 0, mmCP_RB0_BASE)`, `RREG32_SOC15(GC, 0, mmVM_L2_STATUS)`, or `WREG32_SOC15(GC, 0, mmCP_RB_WPTR, value)`.
3. `SOC15_REG_OFFSET` expands to `adev->reg_offset[ip##_HWIP][inst][reg##_BASE_IDX] + reg`, so both the numeric offset and the paired base-index macro participate in address construction.
4. The computed MMIO address is read, written, added to a register table, or embedded into ring/packet setup code.

This header therefore affects behavior indirectly. A wrong offset or base index can redirect graphics initialization, VM programming, CP ring setup, KFD queue/MQD setup, shader context programming, cache invalidation, interrupt handling, or debug/status polling to the wrong hardware register while still compiling.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time address data for GC MMIO registers.
- Hardware state reached by consumers includes GRBM selection/status, CP rings and queues, MEC/ME/CPC/CPF state, VM page-table and invalidation state, shader program/user-data state, compute dispatch state, cache/TCC/ATC controls, tile-mode/RB configuration, GDS state, interrupt enables/status, doorbells, scratch/debug registers, power/clock controls, and EDC/ECC counters.
- The generated `*_BASE_IDX` values are part of the state-addressing contract. Even though all visible values are `0`, consumers still token-paste and require the paired macro names.
- Duplicate offsets are semantic aliases or alternate register views, not necessarily collisions. Consumers may choose one alias based on ring generation, shader stage, indexed debug view, or legacy naming compatibility.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and several PSP/powerplay files.
- The matching bitfield dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`; this chunk supplies offsets and base indexes, not masks, shifts, or field meanings.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h` supplies default values for some registers in the same GC 9.0 register map.
- SOC15 address construction depends on `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and offset variants.
- Runtime address bases come from `adev->reg_offset`, initialized through SOC15 ASIC-specific base setup such as `vega10_reg_base_init`, `vega20_reg_base_init`, `arct_reg_base_init`, and related paths declared in `soc15.h`.
- Neighbor generated GC offset headers such as `gc_9_1_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_1_offset.h`, `gc_10_1_0_offset.h`, and `gc_10_3_0_offset.h` are comparison points but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset can silently redirect MMIO access to a different register or reserved address.
- Macro names are API. Token-pasting users require exact `mm` names and exact `_BASE_IDX` companion names; spelling, stage suffixes, and instance numbers are not cosmetic.
- `mmCP_CPF_DEBUG` is a generated exception without a visible `*_BASE_IDX` partner. Code using `SOC15_REG_OFFSET(GC, 0, mmCP_CPF_DEBUG)` would not compile unless a local base-index alias is supplied elsewhere.
- The chunk boundary cuts through `gc_cppdec`; validators should expect the CP pipe interrupt/status sequence to continue in the next chunk, starting after `mmCP_ME2_PIPE0_INT_CNTL_BASE_IDX`.
- Shared offsets must be preserved. Aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, SQ debug word views, and thread-trace word views may be intentionally consumed under different semantic names.
- Repeated VM context and invalidate-engine runs encode array-like hardware layout through explicit macro names. Off-by-one edits in these sequences would still look regular but program the wrong VM context or invalidate engine.
- Register families mix control, status, debug, privilege, error, EDC/ECC, and memory aperture state. A consumer must know read/write permissions and side effects from the matching mask/default docs or hardware spec; offsets alone do not encode safe access semantics.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2510 are not a standalone complete header.
- Because the file is generated, manual edits are high risk unless tied to an authoritative hardware register database or documented ASIC-specific correction.

## Unresolved Cross-Chunk References

- The remainder of `gc_9_0_offset.h` after line 2510 contains the rest of `gc_cppdec`, later GC address blocks, indirect/indexed register definitions, and the closing `#endif`.
- Field-level semantics require `gc_9_0_sh_mask.h`; this chunk cannot determine bit meanings, reset values, write-one-to-clear behavior, or access restrictions.
- Default/reset values require `gc_9_0_default.h` and are not present in this offset chunk.
- Absolute MMIO addresses cannot be resolved from this header alone because `adev->reg_offset[GC_HWIP][inst][segment]` is initialized elsewhere.
- Runtime behavior is implemented outside this chunk in GFX9, GFXHUB, KFD/MQD, virtualization, PSP, and power-management code. This chunk only supplies the symbolic address inputs to those paths.
- The generator or source register database explaining gaps, aliases, missing `mmCP_CPF_DEBUG_BASE_IDX`, and block ordering is not visible in this chunk.


### chunk_b2d3592fb50f_0002 lines 2511-4984

# Chunk Research: chunk_b2d3592fb50f_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 2511-4984

## Scope

This chunk is a generated-style C preprocessor register-offset table for AMD GC 9.0 GPU blocks. It contains only `#define` constants and address-block comments; there are no functions, structs, enums, runtime branches, or executable control flow in this line range.

The visible API surface is 1,217 register offset macros plus 1,217 matching `<macro>_BASE_IDX` macros. Each register macro follows the pattern `mmNAME value`, and each paired base-index macro records the register address space index. In this chunk the base index is `0` for the CP/SPI/HQD/DIDT/CAC/TCP/GDS/RAS blocks and `1` for the context/user config style blocks beginning with `gc_gfxdec0` and `gc_gfxudec`.

## Address Blocks And Macro Families

The chunk starts in the middle of a preceding CP address block, then declares these visible address blocks:

| Lines | Address block | Base address | Visible register span | Count | Main families |
| --- | --- | --- | --- | ---: | --- |
| 2511-2615 | incoming prior block, name outside chunk | inherited from prior chunk | `mmCP_ME2_PIPE1_INT_CNTL` `0x108a` to `mmCP_VMID_STATUS` `0x10bf` | 53 | CP/CPC/CC command processor interrupt, priority, context, VMID, instruction-cache, and status registers |
| 2619-2678 | `gc_cppdec2` | `0xc600` | `mmCP_RB_DOORBELL_CONTROL_SCH_0` `0x1180` to `mmCP_CPC_GFX_CNTL` `0x11ba` | 28 | CP doorbell, EDC counters, MQD, ring-buffer, UTCL1, soft-reset, CPC graphics control |
| 2679-2802 | `gc_spipdec` | `0xc700` | `mmSPI_ARB_PRIORITY` `0x11c0` to `mmSPI_ARB_CNTL_0` `0x11fd` | 60 | SPI arbitration, graphics debug, trap, compute queue reset, CU resource reserve and enable registers |
| 2803-2936 | `gc_cpphqddec` | `0xc800` | `mmCP_HQD_GFX_CONTROL` `0x123e` to `mmCP_HQD_PQ_WPTR_HI` `0x127c` | 65 | HQD/HPD/MQD queue descriptors, PQ/IB pointers, doorbells, EOP, atomic preop, context-save, AQL, error state |
| 2937-2944 | `gc_didtdec` | `0xca00` | `mmDIDT_IND_INDEX` `0x1280` to `mmDIDT_IND_DATA` `0x1281` | 2 | DIDT indirect index/data pair |
| 2945-2994 | `gc_gccacdec` | `0xca10` | `mmGC_CAC_CTRL_1` `0x1284` to `mmSE_CAC_IND_DATA` `0x129e` | 23 | GC/SE CAC, DIDT, EDC, droop, indirect index/data controls |
| 2995-3040 | `gc_tcpdec` | `0xca80` | `mmTCP_WATCH0_ADDR_H` `0x12a0` to `mmTCP_PERFCOUNTER_FILTER_EN` `0x12ba` | 21 | TCP watchpoint addresses/control, GATCL1/UTCL1 status, perf-counter filtering |
| 3041-3280 | `gc_gdspdec` | `0xcc00` | `mmGDS_VMID0_BASE` `0x1300` to `mmGDS_GS_CTXSW_CNT3` `0x137a` | 118 | GDS VMID base/size, GWS/OA per-VMID ownership, resets, context-switch counters |
| 3281-3340 | `gc_rasdec` | `0xce00` | `mmRAS_SIGNATURE_CONTROL` `0x1380` to `mmRAS_TA_SIGNATURE1` `0x13a0` | 28 | RAS signature control, masks, and per-block signature registers |
| 3341-4532 | `gc_gfxdec0` | `0x28000` | `mmDB_RENDER_CONTROL` `0x0000` to `mmCB_COLOR7_DCC_BASE_EXT` `0x038f` | 594 | DB/CB/PA/SPI/VGT/SX/TA graphics context registers |
| 4533-4984 | `gc_gfxudec`, partial | `0x30000` | `mmCP_EOP_DONE_ADDR_LO` `0x2000` to `mmPA_SC_P3D_TRAP_SCREEN_OCCURRENCE` `0x22a3` | 225 | CP user-config/status, scratch, atomics, command buffer metadata, VGT/WD/PA draw state |

## APIs And Consumers

The exported interface is the macro namespace itself. AMDGPU code can include this header and use constants such as `mmCP_HQD_PQ_BASE`, `mmSPI_GDBG_TRAP_CONFIG`, `mmGDS_VMID0_BASE`, `mmDB_RENDER_CONTROL`, or `mmCP_EOP_DONE_ADDR_LO` with register access helpers that expect an `mm` register offset and, separately, its `*_BASE_IDX`.

The chunk does not include accessor definitions. The dependency is therefore one-way: driver code, generated bitfield headers, and register access macros elsewhere depend on these names and exact numeric values. This chunk assumes the surrounding header has include guards and preceding/following address blocks.

## Control Flow

There is no runtime control flow. The only ordering semantics are declarative:

1. Registers are grouped by commented address blocks.
2. Within most blocks, offsets are monotonic but not fully contiguous; gaps are preserved where hardware has reserved or absent registers.
3. Every visible register define is immediately followed by a `_BASE_IDX` define.
4. Repeated indexed register families are expanded manually, such as `SPI_RESOURCE_RESERVE_CU_0..15`, `GDS_VMID0..15`, `PA_SC_VPORT_SCISSOR_0..15`, `PA_CL_VPORT_*_1..15`, and `CB_COLOR0..7`.

## State Model

This header does not own mutable software state. It models hardware state addresses:

- CP/HQD/MQD/PQ/IB/EOP macros identify command processor queue, ring, indirect buffer, fence, atomic, and context-save registers.
- SPI macros identify shader processor arbitration, debug/trap, compute queue reset, and CU reservation controls.
- CAC/DIDT/EDC/RAS macros identify power/current activity and reliability/diagnostic state.
- TCP/GDS macros identify cache/watchpoint and global data share state.
- `gc_gfxdec0` macros identify graphics context state for depth/color buffers, scissor/viewport, shader interpolation, streamout, tessellation, primitive assembly, and rasterization.
- `gc_gfxudec` macros identify user-config and command processor state including counters, scratch registers, command buffer base/size fields, coherency controls, draw index/dispatch addresses, and later VGT/PA/WD draw state.

## Dependencies And Invariants

Important invariants visible in this chunk:

- The pair count is balanced: 1,217 non-`_BASE_IDX` macros and 1,217 `_BASE_IDX` macros.
- `*_BASE_IDX` value `0` covers the initial CP/SPI/HQD/DIDT/CAC/TCP/GDS/RAS address ranges; `*_BASE_IDX` value `1` begins at `gc_gfxdec0` and continues through the visible `gc_gfxudec` range.
- Some offsets intentionally have multiple macro names. Visible aliases include `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD` at `0x125e`, `mmCP_HQD_HQ_SCHEDULER0`/`mmCP_HQD_HQ_STATUS0` at `0x1265`, `mmCP_HQD_HQ_CONTROL0`/`mmCP_HQD_HQ_SCHEDULER1` at `0x1266`, `mmCP_PIPEID`/`mmCP_RINGID` at `0x00d9`, and several CP/CP_ME atomic preop aliases at `0x205d..0x2062`.
- Repeated families use stable numeric strides that downstream code may assume when programming arrays of registers, even though the header itself does not express them as arrays.

## Risks

- Because this is a generated register map, a single incorrect hex offset or base index can cause writes to the wrong hardware register. There is no type checking around the macros.
- Duplicate offsets are not necessarily errors; several are semantic aliases. Validation scripts must distinguish expected aliases from accidental collisions.
- The chunk starts and ends on non-file boundaries. Merging must not treat the first visible CP registers as the start of their address block or `gc_gfxudec` as complete.
- Numeric gaps are common and should not be compacted by hand. They likely correspond to reserved hardware space or registers represented elsewhere.
- The macro namespace is global after inclusion; renaming, deleting, or reordering aliases may break existing driver call sites or generated tables even if values are unchanged.

## Unresolved Cross-Chunk References

- The address-block comment for the first visible lines is outside this chunk. The preceding chunk is needed to identify the block containing offsets `0x108a..0x10bf` and to capture earlier related CP interrupt-control registers such as `mmCP_ME1_PIPE0_INT_CNTL` through `mmCP_ME2_PIPE0_INT_CNTL`.
- The `gc_gfxudec` block continues after line 4984. Later chunks are needed to complete the user-config register range after `mmPA_SC_P3D_TRAP_SCREEN_OCCURRENCE`.
- The top-level include guard, license, generation provenance, and any file-level comments are outside this chunk.
- Bitfield meanings for these offsets are not present here; companion headers such as `gc_9_0_sh_mask.h` or driver code that writes these registers are needed to interpret individual fields.


### chunk_9067f894fa34_0003 lines 4985-7279

# Chunk Research: chunk_9067f894fa34_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 4985-7279

## Scope

This chunk is the final slice of the generated GFX9 GC register-offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements. The range starts in the middle of the `gc_gfxudec` address block that began earlier in the file, then covers complete later address blocks through the closing `#endif`.

The visible data defines 1,320 register names: 911 normal `mm*` MMIO register offsets, their 911 matching `*_BASE_IDX` constants, and 409 `ix*` indirect register offsets. Every visible `mm*` base-index macro in this range has value `1`. The `ix*` register constants do not have `*_BASE_IDX` partners because they are offsets inside named indirect register spaces.

## APIs And Data Defined

- The exported API is a set of macro names consumed by AMDGPU GC/GFX9 code, for example `mmSQ_THREAD_TRACE_BASE`, `mmRLC_CNTL`, `mmCGTS_SM_CTRL_REG`, `mmMC_VM_FB_SIZE_OFFSET_VF0`, `ixGC_CAC_CNTL`, `ixSQ_WAVE_STATUS`, and `ixDIDT_SQ_CTRL0`.
- For `mm*` macros, the offset macro and its `*_BASE_IDX` macro form a pair. Consumers combine the offset with a SOC15 GC segment selected by the base index.
- For `ix*` macros, the numeric value is an indirect-register index in a specific address block such as `gccacind`, `sqind`, or `didtind`; the same small numeric value can be valid in several indirect spaces.
- The first 160 lines continue `gc_gfxudec` from the previous chunk. Visible families include PA_SC trap-screen counters, SQ thread-trace controls and status, SQC cache/writeback controls, TA CS border-color base address, DB occlusion and Z-pass counters, GDS read/write/atomic/OA controls, and SPI config controls.
- Complete visible `mm*` address blocks include:
  - `gc_perfddec` at base address `0x34000`, defining CP/CPC/CPF/CPG/SPI/SQ/TA/TCP/TCC/TD/GRBM/GUI/PA/SC/SX/DB/CB/GDS/VGT/IA/RMI performance counter data registers.
  - `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` at `0x35400` and `0x35420`, defining ATC L2 and MC VM L2 performance counter low/high result registers.
  - `gc_perfsdec` at `0x36000`, defining performance-counter select and control registers corresponding to the counters in `gc_perfddec`.
  - `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_vml2pldec` at `0x37500` and `0x37530`, defining UTCL2/VM L2 performance-counter configuration, result select, and result control registers.
  - `gc_rlcpdec` at `0x3b000`, defining RLC control, status, save/restore, GPM, CPG, SRM, CGCG, firmware, trap, debug, interrupt, and virtualization-related registers.
  - `gc_pwrdec` at `0x3c000`, defining CGTS and CGTT clock/power-gating control registers for graphics subblocks.
  - `gc_ea_pwrdec` at `0x3c000`, defining `mmGCEA_CGTT_CLK_CTRL`.
  - `gc_utcl2_vmsharedhvdec` at `0x3ea00`, defining VF framebuffer size/offset registers and VM/UTCL2 shared clock control.
  - `gc_hypdec` at `0x3e000`, defining CP hypervisor firmware-address/data registers and RLC GPU IOV/scheduler status and VF error/status controls.
- Complete visible indirect address blocks include:
  - `gccacind`, defining GC CAC control, override, weight, accumulator, SMU message, status, and override registers.
  - `secacind`, defining SE CAC control and override registers.
  - `sqind`, defining SQ wave/debug inspection registers, TTMP/M0/EXEC wave registers, and several interrupt-word aliases.
  - `didtind`, defining DIDT control, stall, tuning, weight, EDC, overflow, rolling power delta, and stall-event counters for SQ, DB, TD, TCP, and DBR units.

## Control Flow

There is no runtime control flow in this chunk. The macros influence execution only after other driver code includes the header and passes the constants to register access helpers.

The normal consuming flow is:

1. A GFX9 source file includes `gc/gc_9_0_offset.h`, often with `gc/gc_9_0_sh_mask.h`.
2. Code names a register symbol directly or through token-pasting register-list macros.
3. SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or related GC accessors combine the `mm*` offset with the base segment selected by `*_BASE_IDX`.
4. Indirect helpers such as DIDT/CAC/SQ indexed accessors use `ix*` constants as indices into an indirect register aperture.

A bad constant therefore changes control flow indirectly by causing later initialization, power management, debugging, virtualization, or performance-monitor code to read or write the wrong hardware register.

## State And Data Effects

- The chunk has no mutable software state and performs no I/O by itself.
- Its constants are compile-time data for deriving GC hardware register addresses or indirect-register indices.
- Runtime state affected by consumers includes SQ thread tracing, shader wave debug state, GDS atomics and OA controls, DB occlusion/Z-pass counters, GC performance counters and selectors, RLC firmware/save-restore/control state, clock-gating and power-gating state, VM/FV framebuffer aperture state, hypervisor/IOV status, CAC power estimates, and DIDT dynamic power-throttling controls.
- The `*_BASE_IDX` value is part of address derivation. In this chunk all visible `mm*` pairs select base index `1`; changing that while leaving the offset intact would still redirect MMIO.
- The indirect `ix*` state is namespace-sensitive. For example, `0x0000` names `ixGC_CAC_CNTL`, `ixSE_CAC_CNTL`, and `ixDIDT_SQ_CTRL0` in different indirect spaces, so callers must use the matching indirect accessor path.

## Dependencies

- The file-level include guard `_gc_9_0_OFFSET_HEADER` opens before this chunk and closes at the end of this chunk.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`; it supplies masks and shifts for fields in many registers whose offsets are defined here.
- Direct users found in this tree include GFX9, SOC15, PSP, GFXHUB, KFD, MXGPU, and Vega10 power-management code, such as `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- The DIDT `ixDIDT_*` constants are consumed by power-management code through DIDT-specific access paths and configuration tables, including `RREG32_DIDT`, `WREG32_DIDT`, and `GPU_CONFIGREG_DIDT_IND` users.
- Absolute MMIO addresses depend on SOC15 base-address tables/macros outside this file. This header provides offsets and base-index selectors, not the final physical address calculation.
- This generated header sits beside related GC register-map headers such as `gc_9_0_default.h`, `gc_9_0_sh_mask.h`, and other ASIC variants (`gc_9_1_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_*_offset.h`, `gc_10_*_offset.h`, and later).

## Risks And Invariants

- Exact generated-register-map fidelity is the central invariant. A one-value change can compile cleanly while programming the wrong GC register.
- Offset/base-index pairs must stay paired for every `mm*` register. All `mm*` register names visible in this chunk have matching visible `*_BASE_IDX` entries, but the chunk starts after earlier registers in the same `gc_gfxudec` block.
- Duplicate numeric offsets are intentional in indirect spaces and aliases. Examples include many `ixSQ_INTERRUPT_WORD_*` names sharing `0x20c0`, and small offsets reused independently by `gccacind`, `secacind`, `sqind`, and `didtind`.
- Performance-counter register groups are highly repetitive. Copy/paste or regeneration drift between data registers in `gc_perfddec` and selector/control registers in `gc_perfsdec` could silently mismatch counters and selectors.
- RLC, power, hypervisor, VM, CAC, and DIDT registers are high-risk operational surfaces. Wrong offsets in these families can affect firmware control, GPU reset/save-restore, power throttling, SR-IOV/virtualization status, or clock gating.
- Token-pasting consumers depend on exact macro spelling, including prefixes (`mm` vs `ix`) and suffixes (`_BASE_IDX`, `_LO`, `_HI`, `_SELECT`, `_CTRL`). Renaming is an ABI break for in-tree C code.
- Because the file is generated-style data, manual edits are risky unless reconciled with the hardware register source database.

## Unresolved Cross-Chunk References

- Lines before 4985 contain the header license, include guard opening, earlier GC address blocks, and the beginning of `gc_gfxudec` at line 4533 with base address `0x30000`. The semantic start of the first visible block is therefore outside this chunk.
- Earlier `gc_gfxudec` registers include the rest of PA/SC, VGT, WD, CP, GRBM, and related families that surround the opening visible macros.
- Field-level meanings, masks, and shifts are outside this chunk in `gc_9_0_sh_mask.h`; this chunk alone cannot validate bit semantics.
- SOC15 base-address definitions and register access helper implementations are outside this file, so final absolute addresses and accessor behavior are inferred from consumers rather than defined here.
- The generator or authoritative ASIC register database is not present in the chunk, so the reasons for reserved gaps, aliases, and exact block ordering remain external.

