# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_993de1ec5d82_0001: lines 1-2548
- chunk_e011cb3c7f6e_0002: lines 2549-5020
- chunk_051bebda9bf7_0003: lines 5021-7502
- chunk_c9af22a0b261_0004: lines 7503-9971
- chunk_16cdf3f82eed_0005: lines 9972-10002

## Synthesized Findings

### chunk_993de1ec5d82_0001 lines 1-2548

# Chunk Research: chunk_993de1ec5d82_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 1-2548

## Scope

This chunk is the opening portion of a generated AMD GPU GC 11.5.0 register-offset header. It starts with the AMD/MIT-style license and the `_gc_11_5_0_OFFSET_HEADER` include guard, then exports preprocessor constants for hardware register offsets and companion base-index constants.

The chunk contains 1,194 register offset macros and 1,194 matching `_BASE_IDX` macros in the requested range, plus the include-guard macro. There are no functions, structs, enums, inline helpers, or executable statements.

## API Surface

The public API in this chunk is entirely macro based:

- `reg...` macros define register offsets as hexadecimal constants.
- `reg..._BASE_IDX` macros define which register base array/index should be used with the offset. Most early GC/MMIO blocks use base index `0`; several perf/hypervisor/power decode blocks use base index `1`.
- Address-block comments group macros by generated hardware block and provide the corresponding hardware base address comment, but the comments are not consumed by C code.

Major address blocks visible in this chunk:

- `gc_sdma0_sdma0dec`, base `0x4980`: SDMA0 public decode registers, including global SDMA control/status, UTCL1 status/invalidation, timestamps, error logging, and queue register windows for queues 0-7.
- `gc_sdma0_sdma0hypdec`, base `0x3e200`: SDMA0 hypervisor/virtualization-facing registers such as microcode address/data, VM context, active function id, reset request, and VM/F32 controls.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma0perfddec`: SDMA0 performance counter select/config and data result registers.
- `gc_sdma0_sdma0pwrdec`: SDMA0 clock/power-control register `regGFX_ICG_SDMA0_CTRL`.
- `gc_grbmdec`: GRBM control, status, trap, reset, error, UTCL2 invalidation range, fence range, and scratch registers.
- `gc_cpdec`: command processor debug/status/stall/busy counters, instruction pointers, ring read/write pointer support, command index/data, queue/stat threshold registers, and debug registers.
- `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`: graphics pipeline, shader, texture, GDS, DB/CB/RB/GB configuration and diagnostic registers.
- `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3`: GCEA DRAM/IO priority, arbitration, credit, latency, and miscellaneous registers.
- `gc_spipdec2`, `gc_rmi_rmidec`, `gc_dbgu_gfx_dbgu_gfx_ports_a_blk`, `gc_pmmdec`, and `gc_utcl1dec`: SPI pipe control, RMI debug/performance, debug-port, PMM, and UTCL1 registers.
- `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`, `gc_gcvmsharedvcdec`, and `gc_gcvml2vcdec`: GC VM shared apertures, VM L2 controls/status/fault reporting, ATC L2 controls, L2 TLB translation-assist registers, VM context controls, invalidate-engine sem/req/ack/range registers, per-context page-table base/end registers, and PTE-cache fragment-size registers.
- `gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_gcatcl2perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcl2tlbprdec`, `gc_gcvml2perfsdec`, and the beginning of `gc_gcvml2pldec`: GCVM/ATC/L2TLB performance counter result/select/config registers.

The register macro naming is the contract used by other AMDGPU source files. Consumers are expected to combine these offset macros with the corresponding `_BASE_IDX` macro through AMDGPU register access helpers/macros defined elsewhere.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the header guard:

- `#ifndef _gc_11_5_0_OFFSET_HEADER`
- `#define _gc_11_5_0_OFFSET_HEADER`

The matching `#endif` is outside this chunk because the full header continues well beyond line 2548.

## State and Data Model

This chunk does not allocate or mutate state. It describes hardware-visible register locations as compile-time constants. The apparent state belongs to the GPU hardware blocks represented by the register names:

- SDMA queues expose ring-buffer state (`RB_BASE`, `RB_RPTR`, `RB_WPTR`, poll addresses), indirect-buffer state (`IB_*`), doorbell state, preemption controls, context status, scheduling controls, and mid-command save/restore data.
- GRBM/CP/GFX pipeline blocks expose busy, stalled, trap, reset, scratch, cache, arbitration, and debug state.
- VM blocks expose aperture limits, page-table base/end registers, invalidation engines, fault status/address/default-address registers, context controls, and per-context PTE-cache settings.
- Performance-counter blocks expose counter select/config/result registers, mostly using base index `1`.

All offsets are encoded as C integer macro literals. The chunk relies on the generated one-register/one-base-index pairing being exact; there is no type system enforcement.

## Dependencies

Direct dependencies in this chunk are minimal:

- C preprocessor support for include guards and macro expansion.
- The broader AMDGPU register-access convention, where register offsets and `_BASE_IDX` values are passed to MMIO access helpers.
- Companion headers outside this chunk that define bit fields, masks, shifts, or higher-level access helpers for these register names.
- Hardware documentation/generator data for GC 11.5.0 register maps; this file is generated data rather than hand-authored logic.

The chunk introduces symbols that may be consumed by many driver modules but does not include other headers itself.

## Risks

- Offset or base-index mistakes have high impact: consumers may read or write the wrong MMIO register, potentially affecting GPU initialization, scheduling, VM invalidation, fault handling, performance counters, or reset paths.
- The repeated SDMA queue register pattern is mechanically regular but vulnerable to copy/generation errors. Queue register windows advance in fixed-looking strides, so one wrong value may be hard to spot in review.
- Several functional areas expose low-level control or fault registers (`SOFT_RESET`, `TRAP_*`, `VM_*`, `INVALIDATE_*`, `PROTECTION_FAULT_*`). Incorrect use by consumers can cause hangs, missed fault reporting, or stale translations.
- `regSDMA0_GPU_IOV_VIOLATION_LOG_BASE_IDX` appears without a visible offset macro in this chunk, unlike the normal offset/base-index pairs. This may be intentional if the offset macro is generated elsewhere or omitted, but it is a local irregularity worth preserving in merged research.
- The header guard opens in this chunk and closes later. An isolated parser or partial include of only this chunk would be syntactically incomplete.
- The chunk ends at line 2548 in the middle of the `gc_gcvml2pldec` performance-counter configuration block, after `regGCUTCL2_PERFCOUNTER3_CFG_BASE_IDX`; later related counter config macros are outside this report.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_gc_11_5_0_OFFSET_HEADER` is outside this chunk.
- Remaining `gc_gcvml2pldec` registers continue after line 2548, so the complete GCUTCL2/GCMC VM L2 performance-counter config set must be resolved in a later chunk.
- Bitfield definitions for these registers are likely in corresponding `*_sh_mask.h` headers and are not visible here.
- Call sites that use these macros through AMDGPU register access helpers are outside this file and should be correlated separately for semantic behavior.
- Later chunks may contain additional GC 11.5.0 register blocks using the same naming and base-index conventions; merged research should avoid treating this first chunk as the complete file.


### chunk_e011cb3c7f6e_0002 lines 2549-5020

# Chunk Research: chunk_e011cb3c7f6e_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 2549-5020

## Scope

This chunk is a generated-style register offset header segment for AMD GC 11.5.0. It exposes preprocessor macros only: each hardware register has a `reg...` offset macro and a companion `reg..._BASE_IDX` macro. There are no functions, structs, runtime branches, or executable control flow in this range.

The visible API is the macro namespace consumed by register read/write helpers elsewhere in the AMDGPU driver. The chunk contains 17 visible address-block segments, with the first and last segments split by the requested chunk boundaries.

## API Surface

The chunk exports C preprocessor constants in this pattern:

- `#define regNAME 0xNNNN`: register offset value.
- `#define regNAME_BASE_IDX N`: register base-index selector, mostly `0` or `1`.

Visible address blocks and major register families:

- Lines 2549-2550: tail of the previous `gc_gcvml2pldec` block. Only `regGCUTCL2_PERFCOUNTER_RSLT_CNTL` and its base index are visible in this chunk.
- Lines 2553-2560: `gc_gcatcl2perfsdec`, base `0x37500`; ATC L2 perf counter select/mode registers.
- Lines 2563-2570: `gc_gcatcl2pfcntldec`, base `0x37510`; ATC L2 perf counter configuration and result control registers.
- Lines 2573-2584: `gc_gcl2tlbpldec`, base `0x37528`; GCL2 TLB perf counter config and result control registers.
- Lines 2587-2590: `gc_gcvmsharedhvdec`, base `0x3ea00`; `GCVM_PCIE_ATS_CNTL`.
- Lines 2593-2606: `gc_gcvml2pspdec`, base `0x3f900`; GCVM/GCU translation bypass, IOMMU enable/control, performance optimization, and translation-fault controls.
- Lines 2609-2612: `gc_gcl2tlbpspdec`, base `0x3f960`; GPUVA VMID translation assist control.
- Lines 2615-3060: `gc_shdec`, base `0xb000`; shader and compute register offsets. This includes SPI pixel/geometry shader program resources, shader checksums, shader user data and accumulators, compute program address/resources, compute dispatch state, restart/start coordinates, static thread management, destination enables, threadgroup IDs, perfcount enable, and reserved SH registers.
- Lines 3063-3524: `gc_cppdec`, base `0xc080`; graphics command processor registers. This includes PFP/ME program counters and interrupt state, ring-buffer base/read/write pointers, PQ/RB doorbell controls, timestamp registers, queue/MQD/HQD graphics state, CP DMA watch registers, CP pipe and ME pipe priority/status groups, ECC first-occurrence registers, busy/status registers, DDID bases, and CPC/CPG/CPF control subsets.
- Lines 3527-3562: `gc_spipdec`, base `0xc700`; SPI arbitration, workload pipe percentage registers for graphics/HP3D/CS0-CS7, per-VMID user accumulation/debug controls, and compute queue reset/context-save controls.
- Lines 3565-3704: `gc_cpphqddec`, base `0xc800`; CP HQD queue state for packet queues, EOP queues, IB state, atomic state, suspend/dequeue controls, MQD base/control, VMID, queue active/control, DDID, and HPD UTCL1 controls.
- Lines 3707-3732: `gc_tcpdec`, base `0xca80`; TCP watchpoint address/control registers for watchpoints 0-3.
- Lines 3735-3908: `gc_gdspdec`, base `0xcc00`; GDS per-VMID base/size for VMID0-15, GWS and OA per-VMID ownership, reset controls, compute max wave ID, context-switch status/counters for CS/PS/GS, and memory clean.
- Lines 3911-3954: `gc_rasdec`, base `0xce00`; RAS signature control, masks, and per-block signature registers for SX, DB, PA, SC, SPI, CB, and BCI.
- Lines 3957-5002: `gc_gfxdec0`, base `0x28000`; large graphics context register block. This includes DB depth/stencil/render state, TA/COHER base registers, PA scissor/viewport/window/clip state, VGT primitive/tessellation/streamout state, SPI PS input and scratch/user data related graphics state, SX blend/downconvert state, PA_SU/PA_CL rasterization state, PA_SC AA/VRS/conservative rasterization/binning state, and CB color target base/view/info/attrib/DCC registers for targets 0-7.
- Lines 5005-5014: `gc_pfvf_cpdec`, base `0x2a000`; PF/VF CP reserved registers plus `CP_MEC_CNTL` and `CP_ME_CNTL`.
- Lines 5017-5020: start of `gc_pfvf_grbmdec`, base `0x2a400`; only `GRBM_GFX_CNTL` and its base index are visible here.

## Control Flow

There is no local C control flow. The only ordering is declarative:

- Address-block comments group related macros.
- Register offsets within a block are mostly monotonic but not always contiguous.
- Consumer code will impose behavior by passing these constants into register access macros, packet emission logic, initialization tables, debug dumps, or perf/RAS handling.

The relevant "flow" risk is therefore data flow through macro expansion: incorrect offsets or base indices would redirect MMIO/register accesses in external users.

## State Represented

The chunk describes hardware-visible GPU state rather than driver-owned memory state:

- VM/translation state: ATS, IOMMU, translation bypass, translation-fault controls, and GPUVA/VMID assist.
- Performance/debug state: GC/ATC/TLB perf counters, SPI arbitration percentages, debug per-VMID controls, TCP watchpoints, RAS signatures.
- Shader/compute state: SPI shader program addresses/resources, user data, accumulators, checksums, compute dispatch and restart/start registers.
- Command processor state: CP rings, doorbells, queues, HQD/MQD state, timestamps, interrupts, pipe controls, ECC/status.
- GDS state: per-VMID GDS/GWS/OA partitioning and context-switch counters.
- Graphics pipeline state: DB/CB/PA/VGT/SPI/SX registers governing depth/stencil, render targets, scissors, viewports, primitive assembly, tessellation, binning, VRS, anti-aliasing, and color compression.
- PF/VF state: virtualization-facing CP and GRBM control registers at the chunk end.

## Dependencies

Visible dependencies are convention-based rather than explicit includes:

- Consumers depend on the `reg...` and `reg..._BASE_IDX` names being stable and matching the generated hardware register database.
- Bitfield definitions are not present here; users likely need companion `*_shift.h` / `*_mask.h` headers for field-level access.
- Register read/write helpers elsewhere in the driver must combine the offset and base index correctly. In this file, `_BASE_IDX` values change by address-block family: shader/CP/GDS/RAS blocks in this range commonly use base index `0`, while GCVM/perf, `gc_gfxdec0`, and PF/VF-visible blocks in this range use base index `1`.
- The address-block comments list byte-like base addresses, while the `reg...` values are register offsets used by the driver macro layer. Consumers must not assume the comment base address plus the macro value is a direct C expression in this header.

## Risks

- Chunk-boundary incompleteness: line 2549 is the tail of an earlier perf-counter block, and line 5020 is the start of `gc_pfvf_grbmdec`; cross-chunk readers need adjacent chunks for full block context.
- Macro-generation assumptions: every functional register needs a matching `_BASE_IDX` macro. Scripts that parse this file should treat paired lines as a unit.
- Sparse offsets: many blocks have holes in the offset sequence. Tools must preserve literal values and must not synthesize missing registers from numeric gaps.
- Names with repeated `BASE`: registers such as `regCB_COLOR0_BASE` produce companion names like `regCB_COLOR0_BASE_BASE_IDX`. Parsers must remove only the terminal `_BASE_IDX` suffix if deriving the register name.
- Base-index changes are semantically significant. Accidentally copying a macro into the wrong address-space family or normalizing all `_BASE_IDX` values would risk incorrect register access.
- The large `gc_gfxdec0` block mixes many pipeline units under one address block, so prefix-based ownership is broader than the block name suggests.

## Unresolved Cross-Chunk References

- The complete `gc_gcvml2pldec` block begins before line 2549. This chunk only sees the final `GCUTCL2_PERFCOUNTER_RSLT_CNTL` pair and cannot describe the full preceding perf-counter set without the previous chunk.
- `gc_pfvf_grbmdec` continues after line 5020. This chunk only sees `GRBM_GFX_CNTL`; adjacent following lines are required for the rest of the PF/VF GRBM block.
- Field semantics, masks, reset values, and legal programming sequences are outside this offset-only chunk and must be resolved from companion generated headers and the driver code that programs these registers.
- External users of these macros are not visible in this chunk, so exact call sites and initialization order remain cross-file research items.


### chunk_051bebda9bf7_0003 lines 5021-7502

# Chunk Research: chunk_051bebda9bf7_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`  
Line range: 5021-7502

## Scope And Purpose

This chunk is part of a generated AMD GC 11.5.0 register offset header. It exposes preprocessor constants for MMIO/register-table offsets and companion base-index constants. The chunk contains 2,406 `#define reg...` lines: 1,203 register offset macros and 1,203 matching `_BASE_IDX` macros. It has no functions, structs, enums, inline helpers, or runtime code.

The source range begins at the tail of the preceding `gc_pfvf_grbmdec` block with `regGRBM_NOWHERE` and then defines full or partial address blocks for PA/SC, SQ, CP, DIDT, SPI, TCP, GDS, UTCL1, PMM, GC CAC, GFXU, RS64 command processor, GL/cache, and performance-counter register spaces.

## API Surface

The public API in this chunk is entirely C preprocessor macro names. Consumers include this header and pass the symbolic offsets to AMDGPU register-access helpers, usually together with the paired `_BASE_IDX` value when the register-access layer needs an address-space/base selection.

Important macro groups visible in this chunk:

- `regPA_SC_*` and `regPA_PH_*` in `gc_pfvf_padec`, covering variable rate shading surface controls, rasterizer/scanner enhancements, binning controls, trap-screen locks, light-shaft event configuration, and related PA/SC FIFO or packer controls.
- `regSQ_*` and `regSH_MEM_*` in `gc_pfvf_sqdec`, covering runtime SQ configuration, debug status, shader trap base/address registers, and shader memory configuration.
- PF-only CP, HPD/ROQ, DIDT, SPI, TCP, GDS, UTCL1, PMM, and GC CAC registers, including `regCP_DEBUG_2`, `regCP_HPD_*`, `regDIDT_*`, `regSPI_*`, `regTCP_*`, `regGDS_*`, `regUTCL1_*`, `regGCR_*`, and `regGC_CAC_*`.
- `regSPI_RESOURCE_RESERVE_CU_*` and `regSPI_RESOURCE_RESERVE_EN_CU_*` in `gc_pfonly2_spidec`, defining per-CU SPI resource reservation and enable offsets.
- `gc_gfxudec` offsets for CP EOP/fence registers, pipeline statistics, scratch registers, CP atomic/preop registers, DMA and semaphore registers, PA trap-screen registers, SQ thread-trace userdata, SQC cache control, TA base addresses, DB occlusion counters, GDS direct/atomic/streamout registers, and SPI config/attribute-ring registers.
- `gc_cprs64dec` offsets for MES and RS64 command processor state, including MES control/status, RISC-like machine CSRs, doorbell controls, local aperture and scratch mappings, CP/RS64 interrupt and queue state, HQD/PQ/MQD-style queue registers, and large repeated `regCP_GFX_RS64_DC_APERTURE*` register families.
- `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec` cache/interconnect controls, status, invalidate, and throttle registers.
- `gc_perfddec` performance counter offsets for CPG/CPC/CPF, GRBM, GE, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, and the start of TCP performance counter registers.

Every non-`_BASE_IDX` register macro in this chunk has a matching `_BASE_IDX` macro with value `1`. The only visible exception to the chunk-level start pattern is that `regGRBM_NOWHERE` at lines 5021-5022 belongs to an address block opened before this chunk.

## Address Blocks

The visible address-block boundaries are:

| Lines | Address block | Base address | Register macro count | First register | Last register in chunk |
| --- | --- | --- | ---: | --- | --- |
| 5021-5022 | preceding `gc_pfvf_grbmdec` tail | previous chunk | 1 | `regGRBM_NOWHERE` | `regGRBM_NOWHERE` |
| 5025-5094 | `gc_pfvf_padec` | `0x2a500` | 34 | `regPA_SC_VRS_SURFACE_CNTL` | `regPA_SC_BINNER_OUTPUT_TIMEOUT_COUNTER` |
| 5097-5118 | `gc_pfvf_sqdec` | `0x2a780` | 10 | `regSQ_RUNTIME_CONFIG` | `regSQ_SHADER_TMA_HI` |
| 5121-5126 | `gc_pfonly_cpdec` | `0x2e000` | 2 | `regCP_DEBUG_2` | `regCP_FETCHER_SOURCE` |
| 5129-5136 | `gc_pfonly_cpphqddec` | `0x2e080` | 3 | `regCP_HPD_MES_ROQ_OFFSETS` | `regCP_HPD_STATUS0` |
| 5139-5168 | `gc_pfonly_didtdec` | `0x2e400` | 14 | `regDIDT_INDEX_AUTO_INCR_EN` | `regDIDT_IND_DATA` |
| 5171-5190 | `gc_pfonly_spidec` | `0x2e500` | 9 | `regSPI_GDBG_WAVE_CNTL` | `regSPI_COMPUTE_WF_CTX_SAVE_STATUS` |
| 5193-5202 | `gc_pfonly_tcpdec` | `0x2e680` | 4 | `regTCP_INVALIDATE` | `regTCP_CNTL2` |
| 5205-5210 | `gc_pfonly_gdsdec` | `0x2e6c0` | 2 | `regGDS_ENHANCE2` | `regGDS_OA_CGPG_RESTORE` |
| 5213-5228 | `gc_pfonly_utcl1dec` | `0x2e600` | 7 | `regUTCL1_CTRL_0` | `regGCRD_CREDIT_SAFE` |
| 5231-5240 | `gc_pfonly_pmmdec` | `0x2e640` | 4 | `regGCR_GENERAL_CNTL` | `regGCR_SPARE` |
| 5243-5540 | `gc_pfonly_gccacdec` | `0x2eb40` | 148 | `regGC_CAC_CTRL_1` | `regSE_CAC_IND_DATA` |
| 5543-5608 | `gc_pfonly2_spidec` | `0x2f000` | 32 | `regSPI_RESOURCE_RESERVE_CU_0` | `regSPI_RESOURCE_RESERVE_EN_CU_15` |
| 5611-6204 | `gc_gfxudec` | `0x30000` | 296 | `regCP_EOP_DONE_ADDR_LO` | `regSPI_ATTRIBUTE_RING_SIZE` |
| 6207-7082 | `gc_cprs64dec` | `0x32000` | 437 | `regCP_MES_PRGRM_CNTR_START` | `regCP_GFX_RS64_INTERRUPT1` |
| 7085-7110 | `gc_gl1dec` | `0x33400` | 12 | `regGL1_ARB_CTRL` | `regGL1C_CTRL2` |
| 7113-7130 | `gc_chdec` | `0x33600` | 8 | `regCH_ARB_CTRL` | `regCHC_STATUS` |
| 7133-7192 | `gc_gl2dec` | `0x33800` | 29 | `regGL2C_CTRL` | `regGL2A_RESP_THROTTLE_CTRL` |
| 7195-7204 | `gc_gl1hdec` | `0x33900` | 4 | `regGL1H_ARB_CTRL` | `regGL1H_ARB_STATUS` |
| 7207-7502 | `gc_perfddec` | `0x34000` | 147 in this chunk | `regCPG_PERFCOUNTER1_LO` | `regTCP_PERFCOUNTER1_HI` |

## Control Flow

There is no executable control flow in this chunk. The effective compile-time flow is inclusion of this guarded header, followed by macro substitution wherever driver code references one of these `reg...` constants. Ordering still matters for human review and generated-registry consistency: address-block comments group related offsets, and the `_BASE_IDX` macro immediately follows each offset macro.

The chunk has several intentional alias patterns where different symbolic names share the same numeric offset, preserving naming compatibility for different hardware/firmware views. Examples visible here include `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` both at `0x1821`, `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` both at `0x2048`, and MES interrupt-vector aliases such as `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO` and their high-half equivalents.

## State Model

The chunk does not allocate or mutate software state. It describes hardware state addresses. State represented by these constants includes:

- PF/VF-visible graphics controls for PA/SC and SQ runtime/debug setup.
- PF-only controls for power/current throttling (`DIDT`), cache and memory-management credit controls, SPI resource limits, and GC CAC telemetry/control.
- Command processor and graphics pipeline counters, fences, EOP completion addresses, scratch registers, semaphore/wait registers, DMA registers, and GDS atomics in `gc_gfxudec`.
- MES/RS64 processor state and queue/context state in `gc_cprs64dec`, including control/status, interrupt, doorbell, local memory apertures, debug state, queue descriptors, and RS64 data-cache aperture maps.
- Cache/interconnect state for GL1/GL2/CH blocks.
- Performance counter low/high register pairs and filter/control-adjacent counters in `gc_perfddec`.

Because these are raw offsets, correctness depends on the numeric values matching the GC 11.5.0 hardware specification and the rest of the generated AMD register database.

## Dependencies And Consumers

This header depends only on the C preprocessor and its own include guard from the file-level header. It includes no other headers in this chunk and defines no types.

Likely consumers are AMDGPU GC 11.5.0 driver code and generated register accessor macros that include this offset header together with corresponding shift/mask headers, such as `gc_11_5_0_sh_mask.h`, and ASIC-specific register access helpers. Those consumers expect:

- The symbolic macro names to remain stable.
- The numeric offsets to be relative to the documented address block layout.
- The `_BASE_IDX` companion macro to be present for every `reg...` macro used with indexed register access.
- Aliased register names to remain available when older code, firmware interfaces, or debug tooling uses an alternate symbolic name for the same offset.

## Risks

- Numeric-offset drift is the central risk. A single wrong constant can redirect reads or writes to unrelated GPU hardware state.
- Alias macros are easy to misinterpret as accidental duplicates. Removing or deduplicating them could break existing call sites or firmware/debug naming expectations.
- The chunk starts and ends mid-file and partially crosses address-block boundaries. `regGRBM_NOWHERE` belongs to a block opened before line 5021, and `gc_perfddec` continues after line 7502 with additional TCP/GL2/performance-counter definitions.
- PF-only and PF/VF blocks are mixed in one generated header. Using a PF-only offset in a VF or virtualization path may be invalid even though the macro is globally visible.
- All visible `_BASE_IDX` values are `1`; consumers that assume a different base index for these blocks would access the wrong register aperture.
- Many registers are low/high pairs. Consumers must preserve correct 64-bit read/write ordering and pairing, but this header cannot enforce that.
- Performance counter register ordering is not uniform across all blocks: for example SPI and PC counters in this range list high before low for several pairs, while many other families use low before high. Code must use symbols rather than infer pair order from sequence.

## Unresolved Cross-Chunk References

- The `gc_pfvf_grbmdec` address-block declaration and base address are in the previous chunk; this chunk only contains its final `regGRBM_NOWHERE` macros.
- The full file-level include guard, copyright, earliest address blocks, and any file-generation provenance are outside this chunk.
- `gc_perfddec` continues after line 7502. This chunk ends at `regTCP_PERFCOUNTER1_HI`; later TCP performance counters, filters, GL2 counters, or other performance blocks must be covered by the next chunk.
- Field definitions, bit masks, and reset/default semantics are not in this offset header chunk. They must be reconciled with companion generated shift/mask headers and hardware documentation.
- Runtime call sites that read or write these macros are outside this chunk, so access permissions, sequencing requirements, register-locking rules, and ASIC-specific conditionals remain unresolved.


### chunk_c9af22a0b261_0004 lines 7503-9971

# Chunk Research: chunk_c9af22a0b261_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 7503-9971

## Scope

This chunk is part of AMD GC 11.5.0 generated register offset metadata. It exports preprocessor constants only: `reg*` MMIO register offsets, matching `*_BASE_IDX` constants for most direct MMIO registers, and `ix*` indexed-register offsets for indirect register spaces. There are no functions, structs, enums, inline routines, executable branches, or local storage declarations in this slice.

The chunk begins inside the prior `gc_perfddec` address block from line 7207, then covers multiple complete address blocks and ends inside the `sqind` address block. The source file itself is protected by `_gc_11_5_0_OFFSET_HEADER`, defined earlier in the file.

## APIs And Macro Surface

- Lines 7503-7740 finish the `gc_perfddec` performance-data register list. Visible families include `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, and `CHA` performance counter data registers. These are mainly `*_PERFCOUNTERn_LO` and `*_PERFCOUNTERn_HI` pairs plus a few filter/control registers such as `regTCP_PERFCOUNTER_FILTER`, `regTCP_PERFCOUNTER_FILTER2`, and `regTCP_PERFCOUNTER_FILTER_EN`.
- Lines 7743-8318 define `gc_perfsdec` at base address `0x36000`. This block contains performance selector/control registers for command processor subunits (`CPG`, `CPC`, `CPF`, `CP`), `GRBM`, geometry blocks (`GE1`, `GE2`), primitive/raster blocks (`PA_SU`, `PA_SC`, `SPI`, `PC`), shader blocks (`SQ`, `SQG`), thread-trace registers, `GCEA`, `SX`, `GDS`, `TA`, `TD`, cache/controller blocks, and more. All direct MMIO entries in this block have `_BASE_IDX 1`.
- Lines 8319-8346 define `gc_grtavfs_grtavfs_dec` at base address `0x3ac00`, exposing `regGRTAVFS_*` register-address/data/control/status macros and `regGFX_ICG_GRTAVFS_CTRL`.
- Lines 8347-8354 define a smaller `gc_grtavfsdec` view at the same base address `0x3ac00`, with `regRTAVFS_RTAVFS_REG_ADDR` and `regRTAVFS_RTAVFS_WR_DATA`.
- Lines 8355-8468 define `gc_cphypdec` at base address `0x3e000`. This is a command-processor hypervisor-facing register window with aliases such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` sharing offset `0x5814`, along with ME/MEC microcode address/data/debug/bound registers. All visible base indexes are `1`.
- Lines 8469-8996 define `gc_rlcdec` at base address `0x3b000`. This large RLC block includes RLC control, status, safe-mode, firmware/ucode address-data windows, indirect/index/data accessors, SRAM/DRAM controls, save/restore state, SPM/performance monitor registers, clock/power controls, debug, IMU, and related command/status macros.
- Lines 8997-9002 define `gc_rlcsdec` at base address `0x3b980`, containing `regRLC_GPM_STAT`.
- Lines 9003-9044 define `gc_pfvfdec_rlc` at base address `0x2a600`, containing PF/VF-visible RLC safe mode, SPM interrupt/control, CSIB address/length, CP scheduler, EOF interrupt, and spare interrupt registers.
- Lines 9045-9178 define `gc_pwrdec` at base address `0x3c000`, covering clock-gating and power controls such as `regCGTS_TCC_DISABLE`, many `regGFX_ICG_*_CLK_CTRL` registers, `regCGTT_*` clock controls, and `regICG_*` controls.
- Lines 9179-9316 define `gc_hypdec` at base address `0x3e000`, covering hypervisor-side graphics priority, GRBM remap/state-register access, RLC/SDMA status, RLC firmware-memory access, KIQ/MEC command interrupts, GC user shader rate controls, and related registers.
- Lines 9317-9350 define `gc_pspdec` at base address `0x3f000`, including MES/PSP debug/index-data windows and GRBM CAM data aliases.
- Lines 9351-9624 define `gc_gfx_imu_gfx_imudec` at base address `0x38000`. It exposes `regGFX_IMU_C2PMSG_0` through `regGFX_IMU_C2PMSG_47`, IMU message flags/access control, power-management IRQ/mutex registers, RLC command/data/status channels, scratch registers, GTS timestamp/offset registers, interrupt controller registers, clock/doorbell/DPM controls, RLC RAM accessors, fence/core/reset/power-good registers, and IMU data RAM access.
- Lines 9625-9632 define `gc_gfx_imu_gfx_imu_pspdec` at base address `0x3fe00`, containing IMU instruction RAM address/data macros.
- Lines 9633-9751 define `gccacind`, an indexed register address space at base `0x0`. It contains `ixGC_CAC_*` accumulator IDs/control for CP, EA, UTCL2 router/VML/walker/ATCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, and RLC counters, followed by transition lookup-table and fixed-pattern performance counter indices.
- Lines 9752-9757 define `secacind`, another indexed address space with `ixSE_CAC_ID` and `ixSE_CAC_CNTL`.
- Lines 9758-9956 define `grtavfsind`, an indexed RTAVFS register file, `ixRTAVFS_REG0` through `ixRTAVFS_REG194`, with one-to-one numeric offsets `0x0000` through `0x00c2`.
- Lines 9957-9971 begin `sqind`, an indexed SQ wave/debug register space. This chunk includes `ixSQ_DEBUG_STS_LOCAL`, `ixSQ_DEBUG_CTRL_LOCAL`, `ixSQ_WAVE_ACTIVE`, `ixSQ_WAVE_VALID_AND_IDLE`, `ixSQ_WAVE_MODE`, `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_TRAPSTS`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_IB_DBG1`.

## Control Flow

There is no runtime control flow in this chunk. The only effective "flow" is preprocessor inclusion: when this header is included, these macros become compile-time constants used by driver code and SOC15 register-access helpers.

The address-block comments partition the generated constants. Consumer code chooses the access path:

- `reg*` constants are intended for direct GC MMIO access, commonly through AMDGPU/SOC15 register helpers that combine hardware IP, instance, register offset, and `_BASE_IDX`.
- `ix*` constants are intended for indirect/indexed register spaces, such as CAC, RTAVFS, or SQ wave debug access.

## State

The chunk declares no mutable program state. The represented hardware state is external GPU register state:

- Performance counter data/select/control macros identify registers that select events, hold low/high counter values, set filters, and control sampling.
- RLC, CP, power, hypervisor, PSP, and IMU macros identify hardware control/status windows whose reads/writes may change GPU firmware, scheduling, reset, clock, debug, or interrupt behavior.
- Indexed `ix*` macros identify offsets inside indirect address spaces; they are not accompanied by `_BASE_IDX` constants.

Most direct MMIO macros in this chunk have a matching `*_BASE_IDX` value of `1`. This is part of the SOC15 address resolution contract and must match the surrounding IP/base-address tables.

## Dependencies

- Depends on the rest of `gc_11_5_0_offset.h` for the include guard, preceding block context, and following `sqind` entries.
- Semantically paired with GC 11.5.0 mask/default headers, especially similarly named `*_sh_mask.h` and `*_default.h` files, for bit layout and reset/default values. This chunk supplies offsets only.
- Consumers in AMDGPU use these names through register-access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_ENTRY_STR`, and indirect wave-read helpers. For example, nearby driver generations read `ixSQ_WAVE_*` constants through `wave_read_ind(...)`.
- Address-block base comments (`gc_perfsdec`, `gc_rlcdec`, `gc_hypdec`, and others) imply dependence on generated ASIC register maps and SOC15 IP discovery/base tables outside this header.

## Risks

- Because this is generated hardware metadata, wrong numeric offsets or `_BASE_IDX` values would compile cleanly but direct reads/writes to incorrect hardware registers.
- The chunk starts mid-block and ends mid-block. Reviewing this range alone cannot prove completeness of `gc_perfddec` or `sqind` families.
- Several names are aliases at the same offset, especially CP hypervisor/non-hypervisor aliases such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR`. Consumers must select the alias that matches privilege/context expectations, even though the compiled value is identical.
- Direct and indexed namespaces use different access mechanisms. Accidentally using an `ix*` constant with direct SOC15 MMIO helpers, or a `reg*` constant with an indirect helper, can silently target the wrong address path.
- RLC, IMU, PSP, hypervisor, clock-gating, and power-management registers are high-impact controls. Even though this chunk is declarative, consumers of these macros need sequencing, privilege, firmware-state, and power-state checks elsewhere.

## Unresolved Cross-Chunk References

- The `gc_perfddec` block begins before line 7503, so the earlier part of its performance counter data register families is outside this chunk.
- The `sqind` block continues after line 9971, including additional SQ wave debug/register entries such as later wave control, scratch, TTMP, `M0`, and execution mask macros.
- Bit fields, masks, and default values for all registers are outside this offset header and must be resolved in companion generated headers.
- Runtime access semantics for `reg*` and `ix*` constants are not defined here; they are supplied by AMDGPU register helpers and hardware-specific driver code in other files.


### chunk_16cdf3f82eed_0005 lines 9972-10002

# Chunk Research: chunk_16cdf3f82eed_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 9972-10002

## Scope

This chunk is the final slice of the generated GC 11.5.0 register-offset header. It is inside the `sqind` address block introduced just before this range, whose visible base address is `0x0`, and it defines SQ wave indirect-register offsets from `ixSQ_WAVE_FLUSH_IB` through `ixSQ_WAVE_EXEC_HI`. The chunk ends with the blank trailer and the closing `#endif` for `_gc_11_5_0_OFFSET_HEADER`.

The content is data-only C preprocessor API. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements in this range.

## APIs And Data Defined

- Defines SQ wave indirect register selector constants:
  - `ixSQ_WAVE_FLUSH_IB 0x010e`
  - `ixSQ_WAVE_FLAT_SCRATCH_LO 0x0114`
  - `ixSQ_WAVE_FLAT_SCRATCH_HI 0x0115`
  - `ixSQ_WAVE_HW_ID1 0x0117`
  - `ixSQ_WAVE_HW_ID2 0x0118`
  - `ixSQ_WAVE_POPS_PACKER 0x0119`
  - `ixSQ_WAVE_SCHED_MODE 0x011a`
  - `ixSQ_WAVE_IB_STS2 0x011c`
  - `ixSQ_WAVE_SHADER_CYCLES 0x011d`
  - `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`, covering `0x026c` through `0x027b`
  - `ixSQ_WAVE_M0 0x027d`
  - `ixSQ_WAVE_EXEC_LO 0x027e`
  - `ixSQ_WAVE_EXEC_HI 0x027f`
- These are `ix` constants rather than `reg` or `mm` constants. They are selector indexes for the SQ indirect register path, not direct MMIO offsets with `*_BASE_IDX` companions.
- The visible paired field definitions are not in this file; the matching field masks and shifts are in `gc_11_5_0_sh_mask.h`, including `SQ_WAVE_HW_ID1`, `SQ_WAVE_HW_ID2`, `SQ_WAVE_POPS_PACKER`, `SQ_WAVE_SCHED_MODE`, `SQ_WAVE_IB_STS2`, `SQ_WAVE_SHADER_CYCLES`, `SQ_WAVE_TTMP*`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_*`.
- Line 10002 closes the include guard opened at the top of the file, making this range responsible for the syntactic completion of the generated header.

## Control Flow

There is no runtime control flow inside this chunk. Consumers use these constants to select wave-state registers through the SQ indirect access mechanism.

The typical consuming flow is:

1. Driver code selects a shader-array/SIMD/wave context through surrounding GFX selection helpers.
2. It writes an SQ indirect index register, with the `ixSQ_WAVE_*` value placed in the index field.
3. It reads or writes the SQ indirect data register to retrieve or modify per-wave state.

For example, GFX wave dump paths in neighboring generation code read constants such as `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_HW_ID1`, `ixSQ_WAVE_HW_ID2`, `ixSQ_WAVE_IB_STS2`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_SCHED_MODE` through `wave_read_ind(...)`. This chunk therefore affects runtime behavior indirectly by providing the numeric selectors used by those register-access helpers.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- The constants describe hardware-visible wave state:
  - execution masks: `EXEC_LO` and `EXEC_HI`
  - hardware identity and queue context: `HW_ID1` and `HW_ID2`
  - instruction-buffer and scheduling state: `FLUSH_IB`, `IB_STS2`, `SCHED_MODE`, `POPS_PACKER`, and `SHADER_CYCLES`
  - scratch and temporary registers: `FLAT_SCRATCH_LO`, `FLAT_SCRATCH_HI`, and `TTMP0` through `TTMP15`
  - scalar special state: `M0`
- Consumers may read these selectors for diagnostics, wave dumps, debugger support, hang analysis, or KFD/GFX state capture. A write-capable consumer could also alter wave state if it uses an indirect write path, though this chunk only provides numeric selectors.

## Dependencies

- The file-level include guard is `_gc_11_5_0_OFFSET_HEADER`; this chunk closes it.
- The preceding context defines the `sqind` address block and earlier SQ wave selectors such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, `ixSQ_WAVE_IB_DBG1`, and others that are commonly read with the constants in this chunk.
- The companion field definition file is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`, especially the `SQ_WAVE_*` field masks around its matching tail section.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc/gc_11_5_0_offset.h` and `gc/gc_11_5_0_sh_mask.h`; other GFX-generation code shows the expected indirect access pattern for these macro names.
- Hardware access depends on generated register definitions outside this chunk for SQ indirect index/data registers, such as `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and field masks like `SQ_IND_INDEX__INDEX__SHIFT`.

## Risks And Invariants

- Numeric selector fidelity is the main invariant. Any change to these values can make wave dumps or indirect wave-state accesses read the wrong SQ register.
- These selectors are ASIC-generation-specific. Similar names exist in other GC offset headers, but not every generation assigns identical values. For example, `ixSQ_WAVE_M0` is `0x027d` here, while some older generated headers use `0x027c`.
- The `TTMP0` through `TTMP15` sequence is contiguous in this chunk and should remain ordered from `0x026c` through `0x027b`; off-by-one edits would silently corrupt temporary-register indexing assumptions.
- `EXEC_LO` and `EXEC_HI` are adjacent at `0x027e` and `0x027f`; consumers usually treat them as a low/high pair for a 64-bit execution mask.
- Because there are no `*_BASE_IDX` companions for `ix` selectors, tooling that expects direct-register `reg`/`mm` pairs must not report these as missing base-index macros.
- The final `#endif` is structurally important. Removing or moving it would break inclusion of the generated header even though it is not tied to a register definition.

## Unresolved Cross-Chunk References

- The opening include guard, license, and all earlier GC 11.5.0 register blocks are outside this chunk.
- The `sqind` address-block marker and earlier SQ wave selector definitions appear immediately before this line range, so this chunk is not independently self-describing without prior context.
- Field-level interpretation depends on `gc_11_5_0_sh_mask.h`; this chunk only provides selector offsets.
- Absolute access mechanics depend on SQ indirect index/data register definitions and the GFX helper code that selects the target wave, SIMD, shader array, XCC, and thread.
- The authoritative generated register database is not present in the chunk, so the reason for gaps such as `0x011b`, `0x011e`-`0x026b`, and `0x027c` cannot be proven from this range alone.

