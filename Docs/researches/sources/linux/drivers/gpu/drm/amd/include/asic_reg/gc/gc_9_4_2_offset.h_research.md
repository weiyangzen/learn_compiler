# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_463c5958a8d5_0001: lines 1-2473
- chunk_92641cba82b3_0002: lines 2474-4921
- chunk_b4f9e058c17c_0003: lines 4922-7413
- chunk_84c439242faf_0004: lines 7414-7687

## Synthesized Findings

### chunk_463c5958a8d5_0001 lines 1-2473

# Chunk Research: chunk_463c5958a8d5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 1-2473

## Scope

This chunk is the opening portion of the AMD GC 9.4.2 register-offset header. It contains the license, include guard, and a generated-style list of preprocessor constants for graphics/compute hardware register offsets. There are no C functions, types, variables, or executable branches in this range; the public API is entirely macro constants consumed by AMDGPU register-access helpers and ASIC-specific driver code.

## Exported API Surface

The header guard is `_gc_9_4_2_OFFSET_HEADER`. The exported symbols follow two main forms:

- `ix*` indirect-register offsets, visible in this chunk for the DIDT indirect block, for example `ixDIDT_SQ_CTRL0`, `ixDIDT_DB_CTRL0`, `ixDIDT_TD_CTRL0`, and `ixDIDT_TCP_CTRL0`.
- `reg*` MMIO register offsets, usually paired with `reg*_BASE_IDX`. The offset macro is the register offset within an address block, while the `_BASE_IDX` macro selects the base entry in `adev->reg_offset[GC_HWIP][instance][base_idx]` style addressing.

The address blocks covered in this chunk are:

- `didtind`, base `0x0`: DIDT/PCC power-throttling indirect offsets for SQ, DB, TD, TCP, and DBR stall, EDC, threshold, weight, and performance-counter controls.
- `gc_cpdec`, base `0x8200`: command-processor decode/status offsets, including CPC/CPF status, busy/stall counters, ME/MEC control, scratch access, ring read pointers, queue thresholds, ROQ/STQ/MEQ state, and privilege-violation address registers.
- `gc_cppdec`, base `0xc080`: command processor front-end, ring, interrupt, VMID, ECC, UTCL1, pipe priority, firmware program-counter start, interrupt-routine start, context, PQ, and CPC instruction-cache controls.
- `gc_cppdec2`, base `0xc600`: scheduler doorbell controls, EDC counters, DSM controls, GFX MQD base/control, RB status, UTCL1 status, and soft-reset/CPC GFX control registers.
- `gc_cpphqddec`, base `0xc800`: HQD/MQD queue state for compute/GFX queues, including PQ/IB/EOP base and pointer registers, doorbell control, dequeue/offload controls, semaphore/message/atomic controls, context-save state, and AQL/PQ write pointers.
- `gc_didtdec`, base `0xca00`: DIDT indirect index/data access and auto-increment enable.
- `gc_ea_gceadec`, base `0xa800`: GCEA DRAM and IO client/group/VC mapping, priority/urgency/quantum controls, address normalization, address decode bank/config/masks/selectors for multiple address-decode instances, latency sampling, and performance counter registers.
- `gc_ea_gceadec2`, base `0x9c00`: GCEA performance result control, EDC counters, DSM controls, TCC crossbar credits, probe controls, error status, DRAM bank arbitration, and address-decode selection.
- `gc_ea_pwrdec`, base `0x3c000`: `regGCEA_CGTT_CLK_CTRL`, the one visible power/clock-control offset in this chunk, using base index `1`.
- `gc_gccacdec`, base `0xca10`: GC CAC/DIDT/EDC/throttle controls and CAC/SE indirect index/data registers.
- `gc_gdsdec`, base `0x9700`: GDS configuration, protection-fault, EDC, DSM, and WD/GDS control/status offsets.
- `gc_gdspdec`, base `0xcc00`: GDS per-VMID base/size mappings for VMID0-15, GWS/OA VMID mappings, reset/resource controls, context-switch counters, and graphics/pixel/geometry shader context-switch counter groups.
- `gc_gfxdec0`, base `0x28000`: the beginning of the graphics context register block. This chunk includes DB render/depth/stencil controls, PA scissor/window/viewport state, CB masks/blend state, CP context IDs, VGT draw and streamout controls, SPI pixel shader input controls, PA clip/viewport/UCP controls, SX blend optimization, DB/CB shader/depth/color controls, VGT shader-stage/tessellation/geometry controls, multisample AA sample location/mask controls, and ends at `regCB_COLOR0_ATTRIB2`.

Several aliases intentionally map distinct symbolic names to the same numeric offset, preserving compatibility with different hardware naming conventions. Examples visible here include `regCP_RB0_BASE` and `regCP_RB_BASE` at `0x1040`, `regCP_RB0_CNTL` and `regCP_RB_CNTL` at `0x1041`, `regCP_ECC_DMA_FIRST_OCCURRENCE` and `regCP_ECC_FIRSTOCCURRENCE` at `0x107a`, `regCP_HQD_DMA_OFFLOAD` and `regCP_HQD_OFFLOAD` at `0x125e`, `regCP_HQD_HQ_SCHEDULER0` and `regCP_HQD_HQ_STATUS0` at `0x1265`, and `regCP_PIPEID` and `regCP_RINGID` at `0x00d9`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard. Runtime behavior is indirect: consumers pass these macros to register accessors such as `SOC15_REG_OFFSET(GC, inst, reg)`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_DIDT`, or `WREG32_DIDT`; those helper macros combine the register offset with the selected IP block instance and the associated `_BASE_IDX`.

The conceptual access flow for `reg*` entries is:

1. Driver code names an ASIC register using a `reg*` macro.
2. Accessor macros also refer to the matching `reg*_BASE_IDX`.
3. The AMDGPU register-offset table supplies the base address for that base index.
4. The final MMIO address is base plus this header's offset macro.

For `ix*` DIDT entries, driver code uses DIDT indirect accessors or writes the DIDT/CAC index/data MMIO registers defined later in this same chunk.

## State Model

This header stores no mutable software state. It defines a static address map for hardware state. The state represented by the constants includes command processor queue/ring state, HQD/MQD queue state, DIDT/CAC power and EDC controls, GCEA address and arbitration controls, GDS VMID/resource state, depth/color/viewport/rasterization pipeline state, shader input state, and VGT draw/streamout/tessellation state.

`_BASE_IDX` values are part of the state-addressing contract. Most CP, HQD, GCEA, GDS, CAC, and DIDT MMIO registers in this chunk use base index `0`; the graphics context block `gc_gfxdec0` uses base index `1`; `regGCEA_CGTT_CLK_CTRL` also uses base index `1`. A wrong base index would address a different hardware register even if the offset value is numerically correct.

## Dependencies And Consumers

Direct includes visible in this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`

The macros are designed to pair with the AMDGPU SOC15 register helper layer and the generated register-mask/default headers for the same ASIC family. Nearby usage confirms this pattern: `gfx_v9_4_2.c` uses `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15` with GC registers, including chunk-visible CAC/DIDT-style controls such as `regGC_THROTTLE_CTRL`, `regGC_THROTTLE_CTRL1`, `regGC_CAC_IND_INDEX`, and `regGC_CAC_IND_DATA`. KFD/Aldebaran code uses `SOC15_REG_OFFSET(GC, 0, ...)` with register names from the same generated register namespace.

This file is not self-sufficient for field-level programming. Bit masks, shifts, and defaults live in companion generated headers such as `gc_9_4_2_sh_mask.h` and default headers, while this file only supplies addresses.

## Risks

- Offset or `_BASE_IDX` drift is high impact. These constants feed direct hardware register reads/writes; an incorrect value can corrupt queue setup, power management, memory addressing, rendering state, or error handling.
- Alias macros are intentional but risky during manual edits. Renaming or deduplicating same-offset entries could break consumers that depend on older or block-specific register names.
- The generated format contains sparse offsets and gaps. Filling perceived holes or assuming contiguous ranges would be incorrect.
- The `gc_gfxdec0` section contains many repeated indexed families, such as viewport scissor/depth, PA_CL viewport transforms, SPI PS input controls, streamout buffers, and AA sample locations. Off-by-one edits in these families are hard to notice in review.
- The chunk mixes multiple address spaces and base indices. Code generation, merge, or review tooling must preserve both the block comments and the `_BASE_IDX` pairs.
- Because this is an include-only macro API, ordinary unit tests are unlikely to catch mistakes. Validation depends on compilation against consumers and hardware/ASIC register tests.

## Unresolved Cross-Chunk References

- This chunk ends in the middle of `gc_gfxdec0`. The next chunk continues the color-buffer register family starting with `regCB_COLOR0_VIEW`, `regCB_COLOR0_INFO`, `regCB_COLOR0_ATTRIB`, DCC/CMASK/FMASK, and later color target instances. Any merged file report should treat `gc_gfxdec0` as spanning this and later chunks.
- Later chunks are expected to define many register names referenced by `gfx_v9_4_2.c`, such as SQ, GRBM, TCP, SPI debug, UTCL2/VML2, and additional CB/DB/PA/VGT/SPI register families not visible or only partially visible here.
- Field masks/shifts and reset defaults are outside this offset header and must be researched from companion generated headers if the merged report needs bit-level behavior.
- The final `#endif` for the include guard is outside this chunk, so full-header syntactic closure must be validated across later chunks.


### chunk_92641cba82b3_0002 lines 2474-4921

# Chunk Research: chunk_92641cba82b3_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 2474-4921

## Scope

This chunk is a middle slice of the generated AMD GC 9.4.2 register-offset header. It contains only C preprocessor constants: `reg<REGISTER>` offset macros and paired `reg<REGISTER>_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The line range starts inside the previous `gc_gfxdec0` address block, whose block marker and base address appear before this chunk. The visible start continues the color-buffer target register sequence for `CB_COLOR0` through `CB_COLOR7`. After that, the chunk contains complete visible address-block sections for `gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, `gc_padec`, `gc_perfddec`, `gc_perfsdec`, `gc_pwrdec`, and `gc_rbdec`, then begins `gc_rlcpdec` and stops at `regRLC_SERDES_NONCU_MASTER_BUSY_1_BASE_IDX`.

## APIs And Data Defined

- The exported API surface is macro data for AMDGPU register-address construction. Each offset macro has a matching `*_BASE_IDX` macro in this chunk.
- The chunk contains 2,412 `#define` directives: 1,206 register offset macros and 1,206 base-index macros.
- `reg<REGISTER>` macros define generated register offsets such as `regCB_COLOR0_VIEW 0x031b`, `regCP_EOP_DONE_ADDR_LO 0x2000`, `regGRBM_CNTL 0x0000`, `regCGTS_SM_CTRL_REG 0x5000`, and `regRLC_CNTL 0x4c00`.
- `reg<REGISTER>_BASE_IDX` macros select the generated GC base segment used by SOC15 address helpers. In this chunk 1,022 base-index definitions use `1` and 184 use `0`.
- Numeric offsets are not globally unique in the chunk. There are visible aliases where different symbolic register names share one offset, especially in `gc_hypdec` CP/RLC hypervisor-visible aliases and generated CP microcode address/data views.

Major visible register families include:

- `CB_COLOR*` render-target color buffer registers: base/base-ext, `ATTRIB2`, view, info, attrib, DCC control/base/base-ext, CMASK/FMASK base and extension registers, and clear words for color targets 0-7. The first target starts mid-block at `regCB_COLOR0_VIEW`, so earlier `CB_COLOR0_BASE`, `CB_COLOR0_BASE_EXT`, and `CB_COLOR0_ATTRIB2` are outside this chunk.
- `gc_gfxudec` user/decode block registers: CP end-of-pipe done/fence addresses, stream-out addresses, primitive written/needed counters, scratch registers, VGT stream-out controls, VGT DMA/index/state registers, shader SPI debug/trap and thread-trace controls, SQ shader/TBA/TMA and performance controls, DB/CB/PA/SX/TCP/TCC/TCA/TA/TD/GDS/RLC/RMI performance counter data, and SPI configuration/wave-limit controls.
- `gc_grbmdec`: GRBM control/status, power, soft reset, clock enable, read/write error, interrupt/trap, chip revision, GFX control, UTCL2 invalidation range, chicken bits, fence ranges, scratch registers 0-7, and async VF violation data.
- `gc_hypdec`: hypervisor and virtualized CP/RLC accessors, including CP PFP/ME/MEC microcode address/data aliases, RLC GPU IOV doorbell, scheduler and config registers, hypervisor semaphore registers, and SDMA status/busy status registers for instances 0-7.
- `gc_padec`: PA/VGT geometry, binning, primitive assembly, stream-out, and scan-converter controls, including VGT debug/perf/count/config registers, PA SC/CL/SU controls, binner counters, screen/scissor/window/guardband-style setup, and tile steering controls.
- `gc_perfddec`: performance counter data registers. It exposes low/high counter data for CPG/CPC/CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI, plus CP latency statistics data.
- `gc_perfsdec`: performance counter selector/control registers matching many of the `gc_perfddec` data blocks. It includes select registers for CPG/CPC/CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI plus block-level counter control registers.
- `gc_pwrdec`: clock-gating, power, compute-unit, shader/TCP/cache clock, and GRBM CGTT controls. The largest repeated pattern here is `CGTS_CU0` through `CGTS_CU15` control registers for SP, LDS/SQ, TA/SQC, SP1, and TCPI controls, followed by many `CGTT_*_CLK_CTRL` and `CGTT_*_SCLK_CTRL` registers.
- `gc_rbdec`: DB/RB/GB/CB backend registers, including DB debug/render/cache/HTILE/stencil/DFSM controls, occlusion counters, CC/RB redundancy/backend disable controls, GB address/backend/GPU/tile/macro-tile mode registers, CB hardware/memory arbiter/DCC config registers, and user-facing RB redundancy/backend disable registers.
- `gc_rlcpdec` start: RLC control/status/safe-mode, RLCV command, reference clock timestamp, GPM timer interrupt/control/status, load-balancer counter max, and initial SERDES non-CU master mask/busy registers.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow indirectly when AMDGPU code compiles register tables or constructs MMIO addresses.

The typical consuming flow is:

1. A GC 9.4.2 implementation file includes this header and `gc_9_4_2_sh_mask.h`.
2. SOC15 helper macros receive a symbolic register name, paste it to `reg<name>` and `reg<name>_BASE_IDX`, and combine the selected base segment with the offset.
3. Driver code uses the computed address in MMIO reads, writes, register golden-setting tables, debug/trap setup, RLC access, performance counter setup, KFD debug support, or graphics initialization.

Visible consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, both of which include this offset header together with the matching mask/shift header.

## State And Data Effects

- This header slice has no mutable C state and performs no reads or writes itself.
- Its constants are compile-time inputs to hardware MMIO address generation.
- Hardware state reached through consumers includes color buffer render target setup, DCC/CMASK/FMASK state, CP end-of-pipe/fence/stream-out state, shader debug and trap state, SQ/SPI thread trace and performance state, GRBM control/status/reset/error state, hypervisor/virtualization access state, PA/VGT geometry and rasterization state, performance monitor selection/data state, clock/power-gating controls, RB/DB/GB backend/tile state, and the start of RLC control/timer state.
- The `*_BASE_IDX` value is as important as the offset. The same numeric offset can resolve to a different absolute address if paired with the wrong base segment.
- Repeated instance patterns encode hardware topology: color targets 0-7, CU controls 0-15, GB tile modes 0-31, GB macro-tile modes 0-15, SQ perf counters 0-15, PA_SC perf counters 0-7, SPI perf counters 0-5, and many 0-3 or 0-7 counter/register groups.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` includes this header for GC 9.4.2/Aldebaran register programming. The visible usage includes golden settings such as `regGB_ADDR_CONFIG`, register tables, and many `SOC15_REG_ENTRY`/`SOC15_REG_GOLDEN_VALUE` references.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` includes this header for KFD/debug support. Visible usage includes TCP watch register stride and `SOC15_REG_OFFSET(GC, 0, regTCP_WATCH*)` address construction.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h` supplies the matching field masks and shifts. This chunk defines offsets only; field semantics require the mask header.
- SOC15 register helper macros and base-address data, including `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, `SOC15_REG_GOLDEN_VALUE`, and related GC base-segment tables, are external dependencies. This chunk only supplies the register offset and base-index tokens they consume.
- Neighbor chunks of the same file supply the include guard, earlier address blocks, earlier parts of `gc_gfxdec0`, the rest of `gc_rlcpdec`, later GC address blocks, and the closing `#endif`.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single changed offset or base index can silently redirect MMIO to a wrong graphics register while still compiling.
- Macro names are part of the API. Token-pasting users depend on exact `reg` prefixes, instance numbers, and `_BASE_IDX` suffixes.
- Offset/base-index pairs must stay aligned. This chunk is locally balanced, but it starts and ends inside larger address-block context, so block-level validation must include adjacent chunks.
- Duplicate offsets must be reviewed as possible generated aliases, not automatically treated as errors. Visible examples include hypervisor and non-hypervisor CP microcode register names sharing offsets.
- Repeated performance-counter and instance blocks are easy to corrupt through copy/paste. A wrong instance number in a macro name can compile while selecting another color target, CU, tile mode, shader engine, counter, or backend register.
- Base-index transitions are meaningful: many `gc_gfxudec`, `gc_hypdec`, `gc_perfddec`, `gc_perfsdec`, `gc_pwrdec`, and `gc_rlcpdec` registers use base index `1`, while GRBM/PA/RB-style blocks in this slice use base index `0`.
- This is generated hardware contract data. Manual edits should be treated as high risk unless backed by an authoritative register-map change.

## Unresolved Cross-Chunk References

- Lines before 2474 contain the header guard, license, earlier address blocks, the `gc_gfxdec0` block marker and base address, and the missing beginning of the `CB_COLOR0` register group.
- Lines after 4921 contain the rest of `gc_rlcpdec`, additional GC register blocks, and the closing include guard. RLC behavior cannot be summarized from this chunk alone.
- Field-level behavior for every visible register depends on `gc_9_4_2_sh_mask.h`, which is outside this requested chunk.
- Absolute MMIO addresses cannot be derived from this chunk alone because the SOC15 base segment table and helper macro definitions are external.
- The generator or hardware register database that explains address gaps, aliases, and block ordering is not present in the chunk.


### chunk_b4f9e058c17c_0003 lines 4922-7413

# Chunk Research: chunk_b4f9e058c17c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 4922-7413

## Scope

This chunk is a generated AMD GC 9.4.2 register-offset header slice. It contains preprocessor constants only: no functions, structs, enums, include directives, local conditionals, or executable statements.

The range starts inside the `gc_rlcpdec` address block after its block comment and early RLC registers appeared in the previous chunk. It ends inside the `gccacind` indexed-register block after `ixGC_CAC_WEIGHT_SPI_1`; the rest of the CAC weight/accumulator indexed registers continue in the next chunk.

Lines 4922-7413 contain 1,212 register or indexed-register constants:

- 1,192 `reg*` offset symbols with matching `<register>_BASE_IDX` companions.
- 20 `ixGC_CAC_*` indexed-register symbols without `_BASE_IDX` companions.
- 250 visible `_BASE_IDX` values are `1`; 942 visible `_BASE_IDX` values are `0`.

## APIs And Data Defined

The exported API surface is a large set of C preprocessor symbols used by AMDGPU register-access macros:

- `reg<REGISTER>` symbols define generated MMIO register offsets, for example `regRLC_INT_STAT 0x4c18`, `regSPI_SHADER_PGM_RSRC3_PS 0x0c07`, `regSQ_CONFIG 0x0300`, `regVM_CONTEXT0_CNTL 0x0880`, and `regMC_VM_XGMI_GPUIOV_ENABLE 0x5abd`.
- `reg<REGISTER>_BASE_IDX` symbols select the base segment used by SOC15 address construction. Most GC, shader, VM, and cache-control blocks use base index `0`; RLC, performance-counter leaf blocks, and VM shared hypervisor registers use base index `1`.
- `ixGC_CAC_*` symbols define offsets for the `gccacind` indexed CAC register space beginning at base address `0x0`; they are not paired with `_BASE_IDX` because indexed-register access paths use an index/data mechanism rather than direct `BASE(...) + reg...` addressing.

Representative visible symbols include `regRLC_GPM_THREAD_ENABLE`, `regRLC_SPM_MC_CNTL`, `regRMI_GENERAL_STATUS`, `regSPI_COMPUTE_QUEUE_RESET`, `regCOMPUTE_PGM_LO`, `regSQ_THREAD_TRACE_STATUS`, `regTCP_INVALIDATE`, `regATC_L2_CNTL`, `regVM_L2_PROTECTION_FAULT_STATUS`, `regVM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, `regMC_VM_FB_SIZE_OFFSET_VF15`, `regMC_VM_HOST_MAPPING`, and `ixGC_CAC_CNTL`.

## Address Blocks Covered

The opening inherited `gc_rlcpdec` portion covers 168 RLC offsets, all with `_BASE_IDX 1`. It includes RLC interrupt/status/control registers, load-balancing and power-gating controls, GPU and reference clock counters, GPM thread control and scratch/general registers, SERDES read/write controls, SPM interrupt and memory controls, SRM command/address/data/index windows, clear-state buffer addresses, CP scheduler control, UTCL1/UTCL2 error/status/prewalker controls, semaphores, DSM/EDC controls, and spare interrupt registers. The first visible symbol is `regRLC_INT_STAT`; the block itself began in the previous chunk.

`gc_rmi_rmidec` starts at line 5260, base address `0x9e00`, and defines 27 direct-register offsets with `_BASE_IDX 0`. It covers RMI general controls/status, subblock status, crossbar and arbiter configuration, demux control, UTCL1 controls/status, UTC unit config, TCIW formatter controls, scoreboard address/data/invalidate/status registers, XNACK/misc debug controls, clock control, and spare registers.

`gc_shdec` starts at line 5318, base address `0xb000`, and is the largest visible direct shader block with 256 offsets using `_BASE_IDX 0`. It covers SPI shader program resources for PS/VS/GS/ES/HS/LS and NGG variants, PS input/output address and control registers, shader resource ring sizes, compute dispatch scratch and queue controls, compute thread/dispatch/tg controls, compute shader program address/resource/user-data registers, trap and debug controls, dispatch tunnel controls, static-thread management, and duplicated `COMPUTE_USER_DATA_*`/`COMPUTE_TMPRING_SIZE_*` families through `regCOMPUTE_NOWHERE`.

`gc_shsdec` starts at line 5834, base address `0x9000`, and defines 70 offsets with `_BASE_IDX 0`. It covers shader/SPI debug and trap state visible through the shader sequencer side: `SX_DEBUG_1`, shader/compute private base registers, GPR resource controls, scratch base, trap address and config registers, shader and compute trap screens, exception/priority controls, LDS memory control, TBA/TMA controls, round-robin controls, and P1 trap-screen bounds.

`gc_spipdec` starts at line 5978, base address `0xc700`, and defines 54 offsets with `_BASE_IDX 0`. It covers SPI arbiter priorities and burst controls, debug controls, shader poll controls, compute and graphics input controls, BARYC sample controls, resource reserve controls, clock/debug status registers, `SPI_SHADER_*_CHKSUM` registers, per-pipeline priority controls, barrier and late-alloc controls, and arbiter control/status registers.

`gc_sqdec` starts at line 6090, base address `0x8c00`, and defines 153 offsets with `_BASE_IDX 0`. It covers SQ configuration/status, indirect/indexed debug windows, perf counter controls/data, thread trace control/token/mask/status and data registers, SQG control/debug/perf counters, shader arbitration controls, command/control registers, SQC instruction/data cache controls and invalidation, error/status registers, trap control/status, message-status windows, and UTCL1 request/debug/status registers.

`gc_tcdec` starts at line 6400, base address `0xac00`, and defines 54 offsets with `_BASE_IDX 0`. It covers TCP/TCC/TCI/TCA cache invalidation, memory-power/light-sleep controls, probe/debug-index/data windows, hash and attribution controls, cache policy, performance-counter controls, ECC/EDC controls and counters, TC op/debug status, and invalidation-combine control.

`gc_tcpdec` starts at line 6512, base address `0xca80`, and defines 22 offsets with `_BASE_IDX 0`. It covers TCP watchpoint address/control/status registers, cache RAM and probe windows, status/debug controls, clock-gating controls, and TCP performance-counter low/high/control/filter registers.

`gc_tpdec` starts at line 6560, base address `0x9400`, and defines 13 offsets with `_BASE_IDX 0`. It covers texture data/address block status and debug/performance registers, texture cache controls, clock gating, memory power, and EDC counters.

The UTCL2/ATC/L2TLB blocks from lines 6590-6687 define small translation/cache control and performance-counter groups:

- `gc_utcl2_atcl2dec`, base `0xa000`, 20 offsets with `_BASE_IDX 0`, including ATC L2 controls, cache data windows, status, memory power, clock-gating, VMID translation assist, and MM group real-time class controls.
- `gc_utcl2_atcl2pfcntldec`, base `0x37500`, 3 performance-counter config/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_atcl2pfcntrdec`, base `0x35400`, 2 counter result offsets with `_BASE_IDX 1`.
- `gc_utcl2_l2tlbdec`, base `0xa640`, 5 L2 TLB status and VMID translation assist response offsets with `_BASE_IDX 0`.
- `gc_utcl2_l2tlbpldec`, base `0x37570`, 5 L2TLB performance-counter config/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_l2tlbprdec`, base `0x35460`, 2 L2TLB performance-counter result offsets with `_BASE_IDX 1`.

The VM L2 blocks from lines 6688-7211 cover page-walk cache, protection-fault, context, and performance-counter register locations:

- `gc_utcl2_vml2pfdec`, base `0xa100`, 40 offsets with `_BASE_IDX 0`, including `VM_L2_CNTL*`, `VM_L2_STATUS`, dummy-page fault controls, protection-fault controls/status/address/defaults, context1 identity aperture registers, bank-selection overrides, parity/ECC controls, memory power, clock-gating, and UTCL2 EDC config.
- `gc_utcl2_vml2pldec`, base `0x37530`, 9 VM L2 performance-counter config/filter/control offsets with `_BASE_IDX 1`.
- `gc_utcl2_vml2prdec`, base `0x35420`, 2 VM L2 performance-counter result offsets with `_BASE_IDX 1`.
- `gc_utcl2_vml2vcdec`, base `0xa200`, 203 VM-context offsets with `_BASE_IDX 0`, spanning `VM_CONTEXT0_CNTL` through context 15 page-table base/start/end address low/high registers, plus context page-table base high halves and page-table end high halves.

The VM shared blocks from lines 7212-7389 cover virtualization, PCIe ATS, framebuffer aperture, and shared VM state:

- `gc_utcl2_vmsharedhvdec`, base `0x3ea00`, 59 offsets with `_BASE_IDX 1`, including per-VF framebuffer size/offset registers for VF0-VF15, MARC base/relocation/length low/high registers, PCIe ATS control for PF and VF0-VF15, shared active function ID, and XGMI GPU IOV enable.
- `gc_utcl2_vmsharedpfdec`, base `0xa590`, 17 offsets with `_BASE_IDX 0`, including framebuffer offset, system aperture default address, VM steering, virtual reset request, memory power, cacheable DRAM range/control, APT control, local HBM range/lock control, UTCL2 clock control, XGMI local-framebuffer controls, and host mapping.
- `gc_utcl2_vmsharedvcdec`, base `0xa600`, 8 offsets with `_BASE_IDX 0`, including framebuffer location base/top, AGP top/bottom/base, system aperture low/high addresses, and MX L1 TLB control.

`gccacind` starts at line 7392, base address `0x0`, and only the first 20 indexed CAC symbols are visible in this chunk. They cover CAC control/override selection/value and early CAC weight registers for BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, and SPI0/SPI1. The CAC family continues in the next chunk beginning with `ixGC_CAC_WEIGHT_SPI_2`.

## Control Flow

There is no local control flow. The chunk affects runtime only through compile-time macro expansion in other AMDGPU source files.

The normal consumer flow is:

1. GC 9.4.2-specific code includes this offset header and its companion shift/mask header.
2. A register helper such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, or an indirect-register helper token-pastes the symbolic register name into `reg<name>` and, for direct registers, `reg<name>_BASE_IDX`.
3. Base-segment tables and the offset constant are combined into a hardware address.
4. Separate mask/shift constants and driver sequencing decide which bits are read, written, polled, or preserved.

The `ixGC_CAC_*` entries follow a different flow: consumers write or read an indexed CAC register through an index/data or table-driven configuration path instead of direct MMIO base-plus-offset addressing.

## State And Data Effects

This chunk owns no mutable software state. Its constants are compile-time data that route driver reads/writes toward hardware state.

The hardware state reachable through these offsets includes RLC firmware/control state, GPM/SPM/SRM state, clock and power-gating controls, shader program and compute queue configuration, shader trap/debug state, SQ/SQC caches and thread trace state, texture/cache performance counters, UTCL2/ATC/TLB translation state, VM L2 fault and context state, PCIe ATS and SR-IOV VF aperture state, XGMI/host mapping state, and CAC power-accounting state.

The strict state contract is the pair between each `reg*` offset and its `_BASE_IDX`. A correct numeric offset with the wrong base index can target a different register segment. This is especially visible in this chunk because direct GC register blocks mostly use base index `0`, while RLC and several performance-counter/result and VM shared-hypervisor blocks use base index `1`.

Repeated register families are also semantic state. The VM-context block contains regular context 0-15 address tables; the VM shared-hypervisor block contains regular VF0-VF15 tables. Consumers may rely on arithmetic spacing such as `regVM_CONTEXT1_CNTL - regVM_CONTEXT0_CNTL` or on generated register lists, so the relative ordering is part of the effective ABI.

## Dependencies

- The file-level include guard, earlier GC register blocks, and the start of `gc_rlcpdec` are outside this chunk.
- Field meanings and bit-level access require `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`; this offset chunk only supplies register locations.
- Address construction depends on SOC15 base tables and helper macros in AMDGPU register-access code. This chunk provides base-index numbers but not the base-address array or the helper implementations.
- Runtime safety depends on block-specific programming sequences in consumers. For example, RLC safe-mode, shader trap programming, cache invalidation, VM protection-fault clearing, ATS enablement, and VF aperture programming require ordering constraints not represented in this header.
- The `ixGC_CAC_*` symbols depend on an indexed GC CAC access path and on power-management or telemetry code that knows the meaning of CAC weight and accumulator indices.
- Similar register names exist in neighboring GC revisions. This header is the GC 9.4.2 map and should not be mixed with another ASIC revision's shift/mask or offset header without checking numeric differences.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Manual edits to names, offsets, or `_BASE_IDX` values can compile cleanly while sending MMIO to the wrong hardware register.
- The chunk begins mid-address-block. A local reader does not see the `gc_rlcpdec` comment, base address `0x3b000`, or early RLC registers such as `regRLC_CNTL`, `regRLC_STAT`, and `regRLC_SAFE_MODE`.
- The chunk ends mid-`gccacind`. Only the early CAC control/weight indices through `ixGC_CAC_WEIGHT_SPI_1` are visible here; later weight and accumulator indices are in the next chunk.
- `_BASE_IDX` values are not uniform. The RLC block, perf-counter leaf blocks, and VM shared-hypervisor block use `1`, while most direct shader/cache/VM blocks use `0`. Treating all offsets as one base segment would be wrong.
- Offset gaps are expected in generated hardware maps and are not by themselves missing definitions; many gaps likely correspond to reserved, absent, or separately indexed registers.
- Repeated context and VF register families are easy to damage by hand. An off-by-one context, VF suffix, or address half can corrupt page tables, aperture boundaries, or virtualization state.
- Many targets are sensitive controls rather than passive status registers: RLC firmware state, CP scheduling, shader queues, trap/debug controls, cache invalidation, VM protection-fault controls, ATS controls, and XGMI/IOV registers can affect hangs, isolation, recovery, or data visibility if programmed incorrectly.
- Indexed CAC symbols lack `_BASE_IDX` companions by design. Adding direct-register assumptions to them would misroute access.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `gc_rlcpdec`, its base-address comment, and early RLC offsets precede line 4922. This chunk begins at `regRLC_INT_STAT`.
- Previous chunk: file prologue/include guard and earlier GC address blocks are outside this range, so this slice is not independently compilable.
- Next chunk: `gccacind` continues immediately after line 7413 with `ixGC_CAC_WEIGHT_SPI_2`, additional CAC weight registers, and CAC accumulator indices.
- Companion mask/shift definitions for all `reg*` and `ix*` names are outside this file chunk, primarily in the matching GC 9.4.2 shift/mask header.
- Runtime consumers and required ordering for RLC, shader, cache, VM, virtualization, ATS, XGMI, and CAC programming are not visible in this generated offset slice.
- Absolute MMIO addresses cannot be fully resolved from this chunk alone because the SOC15 base tables and indexed-register access mechanisms are external.


### chunk_84c439242faf_0004 lines 7414-7687

# Chunk Research: chunk_84c439242faf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 7414-7687

## Scope

This chunk is the final segment of the generated AMD GC 9.4.2 register-offset header. It contains only preprocessor `#define` constants and address-block comments. There are no C functions, structs, enums, local includes, runtime branches, or executable statements in this range.

The range starts in the middle of the `gccacind` indirect CAC register block, after earlier GC CAC control and weight offsets. It then defines the tail of `gccacind`, the complete small `secacind` block, the visible `sqind` wave/debug offsets, and the closing `#endif` for the file include guard.

## APIs And Definitions

The public API is a set of generated indirect-register offset macros:

- `ixGC_CAC_*` macros for graphics core CAC/DIDT/power instrumentation and throttle pattern registers in the `gccacind` block.
- `ixSE_CAC_*` macros for shader-engine CAC control/override registers in `secacind`.
- `ixSQ_*` macros for shader queue wave debug/status registers in `sqind`.
- No matching `_BASE_IDX` macros are defined for these indirect `ix...` entries in this chunk; access is through separate indirect index/data registers defined elsewhere in the same offset header.

Major macro families visible here:

- GC CAC weight offsets for SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker.
- GC CAC accumulator offsets for BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, EA, RMI, SQ lower/upper pairs, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker.
- GC CAC override offsets such as `ixGC_CAC_OVRD_EA`, `ixGC_CAC_OVRD_RMI`, `ixGC_CAC_OVRD_BCI`, `ixGC_CAC_OVRD_CB`, `ixGC_CAC_OVRD_CP`, `ixGC_CAC_OVRD_DB`, `ixGC_CAC_OVRD_GDS`, `ixGC_CAC_OVRD_IA`, `ixGC_CAC_OVRD_LDS`, `ixGC_CAC_OVRD_PA`, `ixGC_CAC_OVRD_PC`, `ixGC_CAC_OVRD_SC`, `ixGC_CAC_OVRD_SPI`, `ixGC_CAC_OVRD_CU`, `ixGC_CAC_OVRD_SQ`, `ixGC_CAC_OVRD_SX`, `ixGC_CAC_OVRD_SXRB`, `ixGC_CAC_OVRD_TA`, `ixGC_CAC_OVRD_TCC`, `ixGC_CAC_OVRD_TCP`, `ixGC_CAC_OVRD_TD`, `ixGC_CAC_OVRD_VGT`, `ixGC_CAC_OVRD_WD`, `ixGC_CAC_OVRD_UTCL2_ROUTER`, `ixGC_CAC_OVRD_UTCL2_VML2`, and `ixGC_CAC_OVRD_UTCL2_WALKER`.
- Stall/throttle pattern offsets for EDC, PCC, power brake, and fixed-pattern performance counters, including `ixPWRBRK_STALL_PATTERN_CTRL`.
- SE CAC offsets `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`.
- SQ wave offsets for status, mode, trap status, hardware ID, allocation state, instruction buffer state, PC, instruction dwords, temporary registers, `M0`, `EXEC`, and interrupt-word aliases.

## Control Flow

There is no direct control flow in this header chunk. The constants participate in runtime paths when other code writes an indirect-index register with one of these offsets, then reads or writes the paired indirect-data register.

Visible GC 9.4.2 consumers include:

- `gfx_v9_4_2_set_power_brake_sequence()` writes `ixPWRBRK_STALL_PATTERN_CTRL` to `regGC_CAC_IND_INDEX`, composes a `PWRBRK_STALL_PATTERN_CTRL` field value, then writes it through `regGC_CAC_IND_DATA`.
- `wave_read_ind()` in `gfx_v9_4_2.c` takes an `ixSQ_WAVE_*` address, packs it into `regSQ_IND_INDEX` with wave and SIMD selectors plus `SQ_IND_INDEX__FORCE_READ_MASK`, and returns `regSQ_IND_DATA`.
- `gfx_v9_4_2_log_cu_timeout_status()` calls `wave_read_ind()` with `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_INST_DW0`, `ixSQ_WAVE_INST_DW1`, and `ixSQ_WAVE_IB_STS` to log timed-out wave state.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- `ixGC_CAC_*` values identify indirect CAC registers that can control or report graphics core activity-counting, weighting, accumulator, override, stall-pattern, throttle, and fixed-pattern counter state.
- `ixSE_CAC_*` values identify shader-engine CAC control and override state.
- `ixSQ_WAVE_*` values identify per-wave SQ state, including current PC, execution mask, instruction words, trap/status fields, register allocation metadata, temporary registers, and instruction-buffer debug/status fields.
- Several macro groups represent multi-register values. SQ accumulator lower/upper pairs and wave PC/EXEC/instruction low/high pairs require consumers to combine two 32-bit reads in the correct order.
- The SQ interrupt-word macros at lines 7677-7684 intentionally alias the same offset `0x20c0` under AUTO/CMN/WAVE and high/low/context-ID names; field interpretation is resolved by sibling mask/shift definitions and consumer semantics.

## Dependencies

- Direct includers of `gc_9_4_2_offset.h` visible in this repository are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.
- Bitfield layouts for the registers in this chunk are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`.
- CAC indirect access depends on `regGC_CAC_IND_INDEX` and `regGC_CAC_IND_DATA`, defined earlier in the same offset header, plus SOC15 register access helpers such as `WREG32_SOC15`.
- SQ indirect access depends on `regSQ_IND_INDEX`, `regSQ_IND_DATA`, `SQ_IND_INDEX__*` shift/mask macros, and the selected SE/SH/SIMD/wave context in the calling code.
- These offsets are generated ASIC ABI data. Their authoritative source is outside this chunk, likely AMD's register database or generation pipeline.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. Any changed offset can silently redirect indirect reads or writes to the wrong hardware register while still compiling.
- The chunk starts after the beginning of `gccacind`, so the complete CAC block requires the previous lines for control registers and early weight definitions.
- Indirect register offsets are not normal MMIO addresses. Treating `ix...` values as direct `reg...` offsets would access the wrong address path.
- Repeated accumulator and weight families are vulnerable to generated-table or manual copy drift. Counted suffixes are not always contiguous across the whole numeric space, so gaps should not be normalized without hardware documentation.
- Several aliases intentionally share one value, especially the SQ interrupt-word macros at `0x20c0`. Deduplicating them would remove semantic names used by different consumers or field views.
- Wave-state reads are context-sensitive. Consumers must select the intended shader/SIMD/wave and use the matching SQ indirect index packing; the offset macro alone does not identify a complete hardware instance.
- The visible `ixSQ_WAVE_TTMP*` sequence skips `TTMP2` in this ASIC header. That may be intentional for GC 9.4.2 and should be verified against the generated source before assuming an omission.

## Unresolved Cross-Chunk References

- Earlier lines contain the include guard opening, direct MMIO register offsets, `regGC_CAC_IND_INDEX`, `regGC_CAC_IND_DATA`, `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and the beginning of the `gccacind` block.
- Sibling `gc_9_4_2_sh_mask.h` lines define the fields for `GC_CAC_*`, `SE_CAC_*`, `SQ_IND_INDEX`, `SQ_IND_DATA`, and `SQ_WAVE_*` registers; this chunk only supplies offsets.
- Runtime semantics for CAC weights, accumulator reset/clear behavior, override programming, throttle patterns, and fixed-pattern performance counters require the AMDGPU power/gfx code and hardware documentation outside this line range.
- The full consumer set cannot be proven from this chunk alone because many macro names are shared across ASIC-specific headers; include selection determines which generated offset value is active in each translation unit.

