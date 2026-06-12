# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e8d1a81f639b_0001: lines 1-2486
- chunk_952584678163_0002: lines 2487-5013
- chunk_96aff36230d1_0003: lines 5014-7492
- chunk_6a0beba33605_0004: lines 7493-9943
- chunk_cad84ef641f9_0005: lines 9944-12094

## Synthesized Findings

### chunk_e8d1a81f639b_0001 lines 1-2486

# Chunk Research: chunk_e8d1a81f639b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`  
Line range: 1-2486

## Scope

This chunk is the opening slice of the generated AMD GC 11.0.3 register offset header. It contains the MIT-style AMD copyright/license block, opens the `_gc_11_0_3_OFFSET_HEADER` include guard, and then exports C preprocessor constants for MMIO register offsets and their companion base-index selectors.

The range covers complete SDMA0 and SDMA1 public decoder blocks, SDMA hypervisor/performance blocks, GRBM and CP front-end status/control offsets, PA/SQ/SPI/texture/GDS blocks, and the beginning of the render-backend DB block. The range ends inside `gc_rbdec` at `regDB_DEBUG5`, so the render-backend block continues in the next chunk.

## APIs And Exports

The exported API surface is macro-only:

- `reg<NAME>` macros map symbolic GC 11.0.3 register names to generated register offsets.
- `reg<NAME>_BASE_IDX` macros select the register base aperture used by AMDGPU register helpers.
- `// addressBlock:` and `// base address:` comments group generated ranges but do not create C symbols.

Address blocks visible in this chunk:

- Lines 28-885: `gc_sdma0_sdma0dec`, base comment `0x4980`, exports SDMA0 core registers and queues 0-7. Offsets run from `regSDMA0_DEC_START` at `0x0000` through `regSDMA0_QUEUE7_MIDCMD_CNTL` at `0x0333`; visible base indices are `0`.
- Lines 886-1743: `gc_sdma0_sdma1dec`, base comment `0x6180`, mirrors the SDMA0 core/queue layout for SDMA1. Offsets run from `regSDMA1_DEC_START` at `0x0600` through `regSDMA1_QUEUE7_MIDCMD_CNTL` at `0x0933`; visible base indices are `0`.
- Lines 1744-1785 and 1786-1827: `gc_sdma0_sdma0hypdec` and `gc_sdma0_sdma1hypdec`, base comments `0x3e200` and `0x3e280`, export SDMA microcode, VM context, virtualization reset, context/public register type, VM control, and F32 control offsets. These use base index `1`.
- Lines 1828-1847 and 1848-1867: SDMA0/SDMA1 performance-selection blocks, exporting counter config, result control, misc control, and counter select offsets. These use base index `1`.
- Lines 1868-1883 and 1884-1899: SDMA0/SDMA1 performance-data blocks, exporting low/high counter result offsets. These use base index `1`.
- Lines 1900-1985: `gc_grbmdec`, base comment `0x8000`, exports GRBM control/status, soft reset, clock enable, read/write error, trap, UTCL2 invalidation, fence range, scratch registers, and async VF violation-data offsets. Base index is `0`.
- Lines 1986-2107: `gc_cpdec`, base comment `0x8200`, exports command processor debug/status, busy/stall counters, header dumps, ring read/write pointer status, ROQ/STQ/MEQ thresholds and availability, command index/data, interrupt debug, and privilege violation offsets. Base index is `0`.
- Lines 2108-2171: `gc_padec`, base comment `0x8800`, exports VGT, IA/WD UTCL1, GE, CC_GC, PA_CL, and PA_SU/SC FIFO/control offsets. Base index is `0`.
- Lines 2172-2241: `gc_sqdec`, base comment `0x8c00`, exports SQ/SQC/LDS/SP config, arbitration, debug/trap/watch registers, indirect index/data, command, and SQC misc config offsets. Base index is `0`.
- Lines 2242-2385: `gc_shsdec`, base comment `0x9000`, exports SX/SPI debug, SPI config, wave-lifetime limit/status, load-balancer, export/scoreboard buffer, CSQ active count, BCI/SPIS debug, and trap-screen offsets. Base index is `0`.
- Lines 2386-2413: `gc_tpdec`, base comment `0x9400`, exports TD and TA control/status/scratch offsets. Base index is `0`.
- Lines 2414-2441: `gc_gdsdec`, base comment `0x9700`, exports GDS config/status/protection-fault, EDC, and DSM control offsets. Base index is `0`.
- Lines 2442-2486: start of `gc_rbdec`, base comment `0x9800`, exports initial DB debug, stutter-control, credit/watermark, subtile/cacheline/FIFO, burst, ring, memory-arb, and exception-control offsets. This block is incomplete in this chunk.

## Control Flow

There is no executable control flow. The file is declarative generated C preprocessor data:

1. The include guard is opened.
2. Address-block comments identify the hardware register decoder and nominal base address.
3. Offset macros are emitted in hardware-register order, with gaps for unlisted registers.
4. Each offset macro is paired immediately with a `_BASE_IDX` macro.

Runtime behavior belongs to code that includes this header. AMDGPU GC/SDMA/GFX code passes these offsets and base indices to register access helpers; field encoding, access ordering, side effects, and privilege constraints are not represented here.

## State Model

The macros describe hardware-visible register locations, not software-owned state.

The SDMA decoder blocks model two SDMA engines. Each engine exposes global state for timestamps, power/control, GB address config, status, watchdog, EDC, atomics, UTCL1/XNACK/TLBI, ordering, error logs, scratch RAM, queue reset, firmware status, and AQL/IOV-related status. Each engine also exposes eight repeated queue register sets containing ring buffer base/read/write pointers, read-pointer writeback addresses, IB control/base/size/offset, skip/context status, doorbell/log/offset, CSA address, scheduling/preemption, write-pointer polling, AQL control, minor pointer update, RB preempt, and mid-command data/control registers.

The SDMA hypervisor blocks expose per-engine firmware and virtualization state: microcode address/data/selfload, broadcast microcode access, VM context ranges/control, active function ID, virtual reset requests, register type classification, VM control, and F32 control.

The SDMA performance blocks separate selector/config state from result state. `perfsdec` contains counter configuration and event-selection registers; `perfddec` contains low/high result registers for aggregate and per-counter values.

The GRBM and CP blocks expose top-level graphics front-end state. GRBM covers global busy/status, soft reset, clocking, trap/error handling, invalidation range, fence ranges, scratch registers, and VF violation reporting. CP covers CPC/CPF/ME/PFP/MEC status, stalls, header dumps, ring pointer state, queue/resource availability, command index/data windows, interrupts, and privilege violation reporting.

The PA, SQ, SHS, TP, and GDS blocks expose geometry, shader, texture, and data-share state locations: VGT/GE/PA/WD/IA controls, shader core and LDS/SQC configs, watch/debug/indirect SQ windows, SPI/SX debug and wave-lifetime controls, texture pipe controls, and GDS protection/EDC/DSM registers.

The visible RB block starts depth-buffer/render-backend state with DB debug registers, stutter/clocking-related controls, credit/watermark and FIFO depths, memory arbitration, ring controls, and exception control. Additional RB state is outside the requested range.

## Dependencies

This chunk has no `#include` directives. Its practical dependencies are external:

- Consumers must include this generated header for GC 11.0.3-specific symbolic register offsets.
- Matching GC 11.0.3 shift/mask headers are required for bitfield positions, masks, and value interpretation.
- AMDGPU register access helpers define how `reg...` offsets combine with `_BASE_IDX` values. In this range, SDMA public blocks use base index `0`, SDMA hypervisor/performance blocks use base index `1`, and the first graphics front-end blocks use base index `0`.
- Hardware register metadata is the source of truth for address-block grouping, base comments, offset values, and absent gaps.
- Neighboring chunks in this same file contain later GC blocks and the include-guard close.

## Risks And Fragility

- This is generated hardware metadata. Manual edits to offsets or base indices would be high risk and likely overwritten by regeneration.
- The SDMA0 and SDMA1 blocks are near-duplicates with a fixed offset shift. Copy/paste consumers can silently select the wrong engine or queue because the macro names differ only by engine and queue number.
- Queue register groups are repetitive but not expressed through arrays or formulas. Code that derives queue offsets arithmetically must match the generated layout, including gaps such as doorbell log/offset and mid-command ranges.
- Base address comments are descriptive. Driver code should use the generated `reg...` and `_BASE_IDX` symbols expected by the AMD register framework rather than recomputing addresses from comments.
- Offsets alone do not encode read/write permissions, clear-on-read/write-one-to-clear semantics, indexed-register protocols, privilege level, reset values, or required delays.
- Several visible registers are control or indirect access windows, such as `regSQ_IND_INDEX`/`regSQ_IND_DATA` and `regCP_CMD_INDEX`/`regCP_CMD_DATA`; incorrect access sequencing is a consumer-side risk not detectable from this header.
- The chunk boundary falls inside `gc_rbdec`. A per-file summary must merge this partial DB/RB state with the continuation after line 2486.

## Unresolved Cross-Chunk References

- Next chunk: continuation of `gc_rbdec` begins immediately after line 2486 with `regDB_DEBUG5_BASE_IDX` and additional DB/RB offsets.
- Next chunks: later GC address blocks, any indirect address blocks, and the closing `#endif` are outside this range.
- Companion files: field masks and shifts for all visible registers must be resolved in the matching GC 11.0.3 `*_sh_mask.h` headers.
- External driver code: call sites that consume `regSDMA*`, `regGRBM_*`, `regCP_*`, `regSQ_*`, `regSPI_*`, `regGDS_*`, and `regDB_*` macros are not visible here.
- Hardware documentation: reset values, access permissions, timing constraints, side effects, and detailed meanings for SDMA queues, GRBM/CP status, SQ/SPI debug windows, GDS protection, and DB controls are not represented by offset macros.


### chunk_952584678163_0002 lines 2487-5013

# Chunk Research: chunk_952584678163_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 2487-5013

## Scope

This chunk is a generated AMD GPU GC 11.0.3 register offset header segment. It exposes C preprocessor constants only: each hardware register name is defined to a register offset, and nearly every register has a companion `<name>_BASE_IDX` macro set to `0`. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The first lines continue an address block that began before this chunk, covering DB/CC/GB/CB macros such as `regDB_FGCG_SRAMS_CLK_CTRL`, `regCC_RB_BACKEND_DISABLE`, `regGB_ADDR_CONFIG`, and `regCB_DCC_CONFIG`. From line 2534 onward, the chunk declares explicit `// addressBlock:` sections.

## APIs And Exports

The public API surface is the set of `#define` symbols consumed by AMDGPU register access code and related generated mask/shift headers. The main exported families visible here are:

- Depth/color/backend and global graphics block offsets at lines 2487-2531: `regDB_*`, `regCC_*`, `regGB_*`, `regCB_*`, and `regCHICKEN_BITS`.
- GCEA fabric/arbitration and credit-control offsets across `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3`, including DRAM/IO client-to-group maps, priority/urgency/quantum registers, SDP credits/reserves, latency sampling, EDC/DSM controls, probe/error/misc registers, backdoor command/data credits, and SDP enable/control registers.
- SPI queue/event and throttle controls in `gc_spipdec2`, then a much larger shader/SPI programming region in `gc_shdec` and SPI arbitration/compute reset controls in `gc_spipdec`.
- RMI/RB/CC interface offsets under `gc_rmi_rmidec`, including general control, snoop, broadcast, RB-to-UTCL1 pipes, MCB, crossbar, and redundancy/disabling controls.
- VM/MMU/translation register families under `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`, `gc_gcvmsharedvcdec`, `gc_gcvml2vcdec`, `gc_gcvml2pspdec`, and `gc_gcl2tlbpspdec`.
- Performance counter read/select/config blocks for GCVML2, GC ATC L2, GCUTCL2, and GCL2TLB.
- Command processor and queue management offsets under `gc_cppdec` and `gc_cpphqddec`, including CP/CPC/CPF/CPG UTCL1 controls, ring buffer registers, MEC/ME/PFP interrupts, AQL/doorbell/GDS controls, microcode and queue scheduler/status registers, MQD/HQD queue descriptors, HQD PQ/IB/EOP state, dequeue state, and context save/suspend registers.
- TCP watchpoint registers under `gc_tcpdec`.
- GDS per-VMID base/size registers under `gc_gdspdec`; the chunk ends mid-block at `regGDS_VMID6_BASE_BASE_IDX`.

All visible `_BASE_IDX` macros are `0`, indicating these offsets are for base index 0 in the generated register-addressing scheme.

## Address Blocks

Explicit address block coverage in this chunk:

- `gc_gceadec`, base `0xa800`, lines 2534-2651: GCEA DRAM/IO arbitration, priority, urgency, SDP, and reserve registers.
- `gc_gceadec2`, base `0x9c00`, lines 2654-2693: remaining GCEA SDP/misc/latency/MAM/EDC/DSM/probe/error controls.
- `gc_gceadec3`, base `0x9dc0`, lines 2698-2713: GCEA SDP backdoor credits, debug, and enable registers.
- `gc_spipdec2`, base `0x9c80`, lines 2718-2723: SPI PQ event and export throttle controls.
- `gc_rmi_rmidec`, base `0x2e200`, lines 2726-2785: RMI interface and RB/CC crossbar controls.
- `gc_pmmdec`, base `0x9f80`, lines 2790-2797: GCR PIO and PMM status/control registers.
- `gc_utcl1dec`, base `0x9fb0`, lines 2802-2807: UTCL1 control/status registers.
- `gc_gcvmsharedpfdec`, base `0xa000`, lines 2812-2865: shared VM, FB/MMIO apertures, fault status, and UTCL2 controls.
- `gc_gcvml2pfdec`, base `0xa080`, lines 2870-2957: GCVML2 controls, TLB state, queues, debug, fault, and walker credit safety registers.
- `gc_gcatcl2dec`, base `0xa300`, lines 2962-2983: ATC L2 controls, status, debug, and SDP port control.
- `gc_gcl2tlbpfdec`, base `0xa380`, lines 2988-2997: L2 TLB status and GPUVA/VMID translation-assist response registers.
- `gc_gcvmsharedvcdec`, base `0xa3a0`, lines 3002-3017: VM FB/AGP/MMIO aperture and L1 TLB control registers.
- `gc_gcvml2vcdec`, base `0xa3e0`, lines 3022-3461: large per-context GCVM L2 region, including contexts 0-15 controls, invalidate engine sem/request/ack/status registers, range/context invalidation state, fault address/status, bank controls, retry fault controls, protection/identity aperture controls, and per-context PF/VF PTE cache fragment size registers.
- `gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_gcatcl2perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcl2tlbprdec`, `gc_gcvml2perfsdec`, `gc_gcvml2pldec`, `gc_gcatcl2perfsdec`, `gc_gcatcl2pfcntldec`, and `gc_gcl2tlbpldec`, lines 3466-3591: performance counter data, select, mode, config, and result controls.
- `gc_rlcsdec`, base `0x3b980`, lines 3596-3601: RLC FED status registers.
- `gc_gcvml2pspdec`, base `0x3f900`, lines 3604-3841: PSP-accessible GCVM/GCUTCL2/GCMC translation, bypass, invalidate, TLB, fault, and translation-assist controls.
- `gc_gcl2tlbpspdec`, base `0x3fb10`, lines 3846-3847: GPUVA/VMID translation-assist control.
- `gc_shdec`, base `0xb000`, lines 3852-4295: shader programming registers for PS/GS/HS, user data, accumulators, shader rings, trap/debug controls, scratch controls, dispatch interleave, resource reserves, and reserved SH registers.
- `gc_cppdec`, base `0xc080`, lines 4300-4773: command processor core, rings, UTCL1, interrupts, doorbells, queue/microcode state, perf counters, VMID/PASID, AQL, GDS, and CPC controls.
- `gc_spipdec`, base `0xc700`, lines 4778-4811: SPI arbitration, work-class percentages, VMID debug controls, compute queue reset, and WF context save.
- `gc_cpphqddec`, base `0xc800`, lines 4816-4953: CP HPD/HQD/MQD queue descriptor, packet queue, IB, EOP, AQL, dequeue, context save, and suspend/DDID state.
- `gc_tcpdec`, base `0xca80`, lines 4958-4983: TCP watchpoint address/control registers for watch slots 0-3.
- `gc_gdspdec`, base `0xcc00`, lines 4986-5013: starts GDS VMID base/size registers and ends before the block is complete.

## Control Flow

There is no runtime control flow in this chunk. Compilation control is a straight preprocessor include expansion: downstream C code includes this header and substitutes symbolic register names with numeric offsets. The only ordering signal is the generated address-block grouping and ascending offset order within most blocks.

## State Model

The chunk models hardware state indirectly. Each non-`_BASE_IDX` macro names one memory-mapped GPU register offset; each `_BASE_IDX` macro identifies the register base index used by register access macros elsewhere in AMDGPU. The hardware state represented includes graphics backend configuration, GCEA arbitration and priority state, VM/MMU context and invalidation state, shader program setup state, CP ring and queue descriptor state, TCP watchpoint state, and GDS VMID allocation state.

Several offset aliases are intentional hardware/API compatibility signals. For example, in the CP block `regCP_RB0_BASE` and `regCP_RB_BASE` share offset `0x1de0`; `regCP_RB0_CNTL` and `regCP_RB_CNTL` share `0x1de1`; `regCP_ME0_PIPE_PRIORITY_CNTS` and `regCP_RING_PRIORITY_CNTS` share `0x1dec`; `regCP_ME0_PIPE0_PRIORITY` and `regCP_RING0_PRIORITY` share `0x1ded`; and in the HQD block `regCP_HQD_DMA_OFFLOAD` and `regCP_HQD_OFFLOAD` both use `0x1fc2`. Consumers may depend on either spelling.

## Dependencies

This header fragment depends on the generated AMD register naming convention and on consumers using compatible register access macros, usually from AMDGPU GC/ASIC support code. The companion bitfield header for this ASIC generation is expected to provide masks and shifts for many of these names. The numeric offsets are meaningful only with the associated GC 11.0.3 address map and base-address/index handling used by the DRM AMDGPU driver.

No local includes or type dependencies are introduced in this line range. The dependency direction is outward: C source files depend on these macros for register reads/writes; this chunk itself does not call or include anything.

## Risks

- A wrong offset or renamed macro here can cause register reads/writes to target the wrong GPU register, which can break VM invalidation, queue scheduling, shader setup, doorbell/ring handling, fault reporting, or debug paths.
- Duplicate-offset aliases must be preserved unless the generated upstream source removes them. Treating them as accidental duplicates during cleanup would break source compatibility with code using either alias.
- The chunk starts in the middle of a prior address block and ends in the middle of `gc_gdspdec`; any merged per-file analysis must account for adjacent chunks to avoid mislabeling block boundaries.
- Because this is a generated header, manual edits are high-risk. Correct fixes should normally come from the source register database/generator rather than ad hoc editing.
- All `_BASE_IDX` values are `0` here. If future ASIC variants introduce nonzero base indices, consumers that assume this invariant globally could be fragile.

## Unresolved Cross-Chunk References

- The address block containing the initial DB/CC/GB/CB lines begins before line 2487, so its block name/base address must be resolved from the previous chunk.
- The `gc_gdspdec` block continues after line 5013; later GDS VMID base/size macros and any additional GDS controls must be resolved from the next chunk.
- Header guards, file-level provenance comments, includes, and generator metadata are outside this chunk and need adjacent chunk reports for full-file context.
- Register mask/shift definitions, if present in companion headers, are outside this file and not visible in this chunk.


### chunk_96aff36230d1_0003 lines 5014-7492

# Chunk Research: chunk_96aff36230d1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 5014-7492

## Scope

This chunk is a slice of the generated AMD GC 11.0.3 register-offset header. It is preprocessor data only: there are no functions, structs, enums, variables, branches, or executable statements. The visible API consists of `#define` constants for graphics-core MMIO register offsets and companion `*_BASE_IDX` constants used by AMDGPU register-address construction macros.

The range starts inside the `gc_gdspdec` address block, after the block comment and after earlier GDS VMID definitions. It ends inside the `gc_gfxudec` address block at `regVGT_TF_RING_SIZE`, before that register's `regVGT_TF_RING_SIZE_BASE_IDX` and before later user/config registers.

Within this exact range there are 2,407 `#define` lines: 1,204 register-offset macros and 1,203 `*_BASE_IDX` macros. The one-count mismatch is caused by the final boundary ending on an offset macro without its base-index partner.

## APIs And Data Defined

The exported names use this shape:

- `reg<REGISTER>`: register offset within the selected generated base segment.
- `reg<REGISTER>_BASE_IDX`: base-segment index for that offset. In this chunk, GDS/RAS use base index `0`; most later GC, PF/VF, PF-only, and GFX user/config registers use base index `1`.

Visible address blocks and line-local coverage:

- Lines 5014-5159 continue `gc_gdspdec` from the previous chunk. This slice covers `regGDS_VMID6_SIZE` through `regGDS_MEMORY_CLEAN`, including GDS VMID base/size entries, GWS VMID ownership registers, OA VMID ownership registers, reset controls, compute max wave id, CS/GFX/PS/GS context-switch status/counters, and memory clean.
- Lines 5162-5205 define `gc_rasdec` at base address `0xce00`. It exposes RAS signature control/mask and signature registers for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- Lines 5208-5424 define `gc_gusdec` at base address `0x33000`. It covers GUS IO priority/urgency/queueing/combining knobs, command read/write and response FIFOs, credit/counter/status registers, BIF-side command/response FIFO controls, and read/write response FIFO controls.
- Lines 5428-6466 define `gc_gfxdec0` at base address `0x28000`. This is the largest complete block in the chunk and covers DB depth/stencil/render registers, PA/SC scissors/viewports/rasterization/sample locations, TA base address registers, coherency destination base registers, VGT/IA/GE primitive and index controls, SPI shader/user-data controls, SX controls, and CB color target registers for color targets 0-7.
- Lines 6470-6478 define `gc_pfvf_cpdec` at base address `0x2a000`, with PF/VF-visible config reserved registers plus `regCP_MEC_CNTL` and `regCP_ME_CNTL`.
- Lines 6482-6486 define `gc_pfvf_grbmdec` at base address `0x2a400`, with `regGRBM_GFX_CNTL` and `regGRBM_NOWHERE`.
- Lines 6490-6550 define `gc_pfvf_padec` at base address `0x2a500`, with variable-rate shading surface controls, PA/SC binner and AA sample-offset controls, mode controls, and VRS surface address/size registers.
- Lines 6554-6574 define `gc_pfvf_sqdec` at base address `0x2a780`, with SQ runtime/thread-trace/TMA address configuration.
- Lines 6578-6624 define `gc_pfonly_cpdec` at base address `0x2e000`, with PF-only CP debug, interrupt, aperture, queue, MES launch trace, DMA, and DFY command registers.
- Lines 6628-6634 define `gc_pfonly_cpphqddec` at base address `0x2e080`, exposing HPD/MES ROQ offsets and status.
- Lines 6638-6666 define `gc_pfonly_didtdec` at base address `0x2e400`, with DIDT index/data and auto-increment related controls.
- Lines 6670-6692 define `gc_pfonly_spidec` at base address `0x2e500`, with SPI command/debug/wavefront context-save status registers.
- Lines 6696-6706 define `gc_pfonly_tcpdec` at base address `0x2e680`, with TCP invalidate, status, debug, and credit registers.
- Lines 6710-6714 define `gc_pfonly_gdsdec` at base address `0x2e6c0`, with `regGDS_ENHANCE2` and `regGDS_OA_CGPG_RESTORE`.
- Lines 6718-6732 define `gc_pfonly_utcl1dec` at base address `0x2e600`, with UTCL1 controls and GCR/GCRD credit/debug registers.
- Lines 6736-6746 define `gc_pfonly_pmmdec` at base address `0x2e640`, with GCR general control and PMM controls/status.
- Lines 6750-7072 define `gc_pfonly_gccacdec` at base address `0x2eb40`, covering CAC aggregation, EDC, throttling, PCC/PWRBRK/DIDT stall patterns, performance counters, GC/SE CAC weights, CAC windows, and SE CAC indirect index/data registers.
- Lines 7076-7140 define `gc_pfonly2_spidec` at base address `0x2f000`, with SPI resource reservation and reservation-enable registers for CU indices 0-15.
- Lines 7144-7492 begin `gc_gfxudec` at base address `0x30000`. This slice includes CP EOP addresses/data, DMA addresses, fence and append data aliases, atomic preop registers, CP memory-controller access registers, semaphore/wait timeout registers, CP DMA ME/PFP controls, IB/ST/DB base and buffer-size registers, indirect draw/dispatch/index addresses, GDS backup addresses, coherency registers, RLC GPM perf counters, `regGRBM_GFX_INDEX`, and early VGT/GE draw setup registers through `regVGT_TF_RING_SIZE`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Emit an address-block comment and base address comment when a new hardware decoder window starts.
2. Emit each `reg...` offset macro.
3. Emit the immediately corresponding `reg..._BASE_IDX` macro.
4. Continue to the next register or address block.

Runtime control flow is external. AMDGPU code includes this offset header, the matching GC 11.0.3 shift/mask header, and base-address definitions, then uses token-pasting macros and MMIO helpers to form absolute addresses. These constants can affect runtime behavior indirectly because incorrect offsets or base indexes send register reads/writes to the wrong hardware location.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that are later used to address hardware state.

Hardware state represented by this range includes:

- GDS VMID allocation, GWS/OA ownership, reset, context-switch accounting, and memory clean state.
- RAS signature collection/checking state for multiple graphics subblocks.
- GUS arbitration, priority, FIFO, credit, and response-tracking state.
- Core graphics pipeline state for depth/stencil buffers, color targets, scissor/viewports, rasterization, primitive assembly, shader/user-data inputs, and sample locations.
- SR-IOV-sensitive PF/VF and PF-only control state for CP, GRBM, PA, SQ, SPI, TCP, GDS, UTCL1, PMM, DIDT, CAC, EDC, and throttling.
- GFX user/config command-processor state including EOP writeback, command DMA, append/fence data, atomics, IB/ST/DB buffers, semaphores, coherency, indirect draw/dispatch addresses, and early draw geometry setup.

The `*_BASE_IDX` value is part of the effective address data. Duplicate numeric offsets are not necessarily aliases unless the base index and address-block context also match.

## Dependencies

- This header depends on the file-level include guard and generated naming convention outside the requested range.
- Consumers need AMDGPU GC register-address machinery, typically macros that combine `reg...` and `reg..._BASE_IDX` with generated base arrays or base-address tables.
- Field-level programming depends on the matching shift/mask header for this ASIC version, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`.
- Runtime users are outside this chunk in AMDGPU GC/GFX/CP/RLC/SOC initialization, ring, queue, interrupt, debug, power, RAS, and SR-IOV paths.
- The PF/VF and PF-only block split implies dependence on virtualization mode and privilege context. This chunk names which offsets exist in each generated window but does not define access policy or legal programming sequences.

## Risks And Invariants

- Register-map fidelity is the main invariant. Any changed numeric offset, base index, or macro name can compile cleanly while redirecting MMIO to unrelated hardware.
- Offset and base-index macros must remain paired. This range starts after the `regGDS_VMID6_BASE` pair and ends before `regVGT_TF_RING_SIZE_BASE_IDX`, so chunk-local pair validation must account for boundary incompleteness.
- Token-pasting consumers depend on exact spelling. Renaming suffixes, changing prefixes, or altering instance numbers breaks compile-time register-table generation.
- Repeated offsets require context. For example, GDS offsets around `0x20c0` overlap numerically with later CP/GFXU offsets, but they are in different address blocks/base contexts. Duplicate-value scanners must include base index and address block.
- Some same-offset names are intentional aliases inside the same block, such as `regCP_APPEND_DATA`/`regCP_APPEND_DATA_LO`, `regCP_APPEND_LAST_CS_FENCE`/`regCP_APPEND_LAST_CS_FENCE_LO`, `regCP_ATOMIC_PREOP_*`/`regCP_ME_ATOMIC_PREOP_*`, and GDS atomic ME aliases.
- PF-only registers should not be treated as generally accessible VF registers. The generated names distinguish PF/VF from PF-only windows, but enforcement is external.
- Many registers are debug, RAS, throttling, EDC, CAC, or reserved/control registers. This header does not encode read-only/write-only/self-clearing behavior, required delays, valid values, or side effects.
- Large repeated families invite mechanical mistakes: CB color target 0-7 blocks, viewport/scissor 0-15 blocks, CAC weight arrays, SPI CU reservation 0-15 arrays, and CP address low/high pairs must preserve sequence and pairing.

## Unresolved Cross-Chunk References

- Previous chunk: the `gc_gdspdec` address-block comment, base address `0xcc00`, and earlier GDS VMID definitions are before line 5014. This chunk begins at `regGDS_VMID6_SIZE`, so `regGDS_VMID6_BASE` and its base index are outside the requested range.
- Next chunk: `regVGT_TF_RING_SIZE_BASE_IDX` and the continuation of `gc_gfxudec` after line 7492 are outside this chunk. Later VGT/GE/PA user/config registers and the file epilogue must be covered elsewhere.
- Matching field masks/shifts are not visible here, so bit meanings and valid programming values cannot be derived from this chunk alone.
- Absolute MMIO addresses cannot be resolved from this file slice alone because the generated base-address arrays/macros are external.
- The hardware register database or generator that explains reserved gaps, aliases, PF-only placement, and block-specific access rules is not present in the chunk.


### chunk_6a0beba33605_0004 lines 7493-9943

# Chunk Research: chunk_6a0beba33605_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 7493-9943

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.3 register offset header. It contains preprocessor constants only: register offset macros named `reg<REGISTER>` and paired `reg<REGISTER>_BASE_IDX` macros. There are no functions, types, storage objects, preprocessor conditionals, or executable statements in this range.

The visible range contains 2,411 `#define` lines: 1,205 register offset macros and 1,206 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `1`. The one-extra base-index macro is a chunk-boundary artifact: line 7493 is `regVGT_TF_RING_SIZE_BASE_IDX`, while the matching `regVGT_TF_RING_SIZE` offset is immediately before this chunk.

The chunk starts inside the already-open `gc_gfxudec` address block from the previous chunk, continues through complete or near-complete command processor, cache/hub, and performance-monitor blocks, and ends after the first two registers of `gc_grtavfs_grtavfs_dec`.

## APIs And Data Defined

This header exports compile-time constants used by AMDGPU GC 11.0.3 code to address graphics-core MMIO registers. The API surface is the macro naming convention:

- `reg<REGISTER>` gives a register offset value.
- `reg<REGISTER>_BASE_IDX` gives the SOC15 register base selector paired with that offset.

Visible address-block coverage:

- Continuation of `gc_gfxudec` at base address `0x30000`: geometry/front-end registers, PA/SC trap-screen and line-stipple state, SQ thread-trace userdata, SQC cache control, TA border-color base, DB occlusion counters, GDS direct/atomic/OA/streamout registers, SPI attribute rings, and related graphics-user offsets. This chunk covers 121 register offsets in this block, from `regVGT_HS_OFFCHIP_PARAM` at `0x224f` through `regSPI_ATTRIBUTE_RING_SIZE` at `0x2447`, plus a boundary-only base index for `regVGT_TF_RING_SIZE`.
- `gc_cprs64dec` at base address `0x32000`: 437 command-processor RS64/MES-era offsets, including `regCP_MES_*` program counter, interrupt vector, machine status/cause/timer/cycle, cache operation, doorbell, scratch, local aperture, performance counter, and general-purpose register macros; `regCP_MES_RS64_*` instruction/data-cache and aperture controls; `regCP_GFX_MDBASE_*` registers; and `regCP_GFX_RS64_*` ME/CE/HCI/BIU/interrupt and aperture register windows. Some names alias the same numeric offset, for example `regCP_MES_INTR_ROUTINE_START` and `regCP_MES_MTVEC_LO` both map to `0x2801`.
- `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec`: GL1/GL1C/GL1I, CH/CHA/CHC/CHCG/CHI, GL2C/GL2A, and GL1H arbitration/control/status registers, including cache controls, arbitration controls, disallow controls, throttle controls, status, and perf-stall controls.
- `gc_perfddec` at base address `0x34000`: 282 performance counter data/result registers, mostly `*_PERFCOUNTER*_LO`, `*_HI`, and result-control or filter registers for CPG, CPGC, CPF, CPC, SQG, SQ, SPI, TD, TCP, TA, GCEA, GRBM, PA, SC, PC, GE, SX, RLC, GDS, GL1/GL2/cache, CB, DB, RMI, GCR, and GUS families.
- `gc_perfsdec` at base address `0x36000`: 304 performance counter select/config/control registers, including `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_CFG`, `*_FILTER`, and counter-control macros for CP, CPG/CPF/CPC, SQ/SQG/SPI, TD/TCP/TA/GCEA, GRBM, PA/PC/GE/SX/RLC/GDS/cache/CB/DB/RMI/GCR/GUS families. This block also includes RLC SPM controls such as ring base/size, write/read pointers, mux select registers, accumulator data/control/status registers, pause/status, clock counters, RSPM request/return registers, and GPU IOV performance counter access registers.
- `gc_gdfll_gdfll_dec` and `gc_gdfll_se_gdfll_dec`: EDC hysteresis control/status offsets for global and shader-engine GDFLL blocks.
- Start of `gc_grtavfs_grtavfs_dec`: `regGRTAVFS_RTAVFS_REG_ADDR` and `regGRTAVFS_RTAVFS_WR_DATA` at offsets `0x4b00` and `0x4b01`; the rest of this block follows in the next chunk.

The minimum visible offset macro in the requested range is `regVGT_HS_OFFCHIP_PARAM` at `0x224f`; the maximum visible offset macro is `regGRTAVFS_RTAVFS_WR_DATA` at `0x4b01`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no visible branching in the requested range. The only ordering is the generated register-map order:

1. Finish part of the graphics-user block inherited from the previous chunk.
2. Define the large CP RS64/MES register block.
3. Define GL1, command-hub, GL2, and GL1H control/status blocks.
4. Define performance-counter data/result offsets.
5. Define performance-counter select/config/SPM offsets.
6. Define small DFLL/AVFS-related blocks at the end of the range.

Runtime sequencing, polling, interrupt handling, cache flushing, performance sampling, and register read/write ordering are implemented by consumers such as AMDGPU GFX, IMU, and GFXHUB code, not by this macro-only header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, acquire locks, or modify driver state.

The constants indirectly affect hardware state whenever consumer code passes them to AMDGPU register access helpers. Incorrect offsets or base indexes in this range could misprogram:

- draw/geometry state such as VGT, GE, PA/SC, SPI, SQ, TA, DB, and GDS registers;
- MES/RS64 command processor firmware state, doorbells, scratch/local apertures, machine-status registers, interrupt vectors, cache controls, and CP aperture windows;
- cache and hub arbitration/throttle controls for GL1, GL2, GL1H, and CH blocks;
- performance counter data and select registers across most GC subblocks;
- RLC streaming performance monitor rings, mux selections, accumulators, clock counters, and RSPM handshakes;
- GDFLL/AVFS control/status paths beginning at the end of the chunk.

Because these are offsets rather than bit masks, the field-level meaning of each register depends on the matching shift/mask header.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h` provides field shift and mask definitions for the registers whose offsets are defined here.
- Local AMDGPU GC 11.0.3 consumers include this header together with the matching shift/mask header in `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`.
- SOC15 register access helpers depend on the `_BASE_IDX` value and the offset macro to compute actual MMIO addresses. All visible pairs route through base index `1`.
- Other GC offset headers in the tree reuse many of the same macro names and numeric offsets for nearby ASIC generations. Translation units must include the correct ASIC-family header to avoid conflicting or stale register definitions.
- The source appears generated from AMD register metadata. This chunk alone cannot verify that the offsets match the hardware database or the public silicon programming guide.

## Risks And Invariants

- Pairing invariant: each `reg<REGISTER>` offset should have exactly one adjacent `reg<REGISTER>_BASE_IDX`. Within this slice there is one visible boundary exception, `regVGT_TF_RING_SIZE_BASE_IDX`, whose offset macro is before line 7493.
- Base-index invariant: every visible `_BASE_IDX` is `1`. Changing a base index independently of its offset would send accesses through the wrong SOC15 base segment.
- Alias risk: several CP/MES symbols intentionally share numeric offsets, such as interrupt-routine names and architectural register aliases. Consumers may rely on either spelling; de-duplicating aliases mechanically could break source compatibility.
- Repetition risk: performance counter blocks are highly regular and span many subunits. Generation or manual-edit mistakes are hard to spot because names differ by counter number, subblock prefix, or `LO`/`HI`/`SELECT` suffix.
- Boundary risk: the chunk starts in the middle of `gc_gfxudec` and ends in the middle of `gc_grtavfs_grtavfs_dec`, so a chunk-only reader cannot infer complete block membership for the first and last register families without adjacent chunks.
- Hardware risk: CP RS64/MES, RLC SPM, cache arbitration, GDS, and performance counter registers are low-level control/status surfaces. Wrong offsets may cause firmware bring-up failures, stuck command scheduling, invalid performance telemetry, hangs during polling, or writes to unrelated GC registers.
- Synchronization risk: these offsets must remain synchronized with the matching `gc_11_0_3_sh_mask.h`, default-value headers, firmware expectations, and ASIC generation selection logic.
- Macro namespace risk: these unscoped preprocessor names become global in any including translation unit. Including incompatible GC-family offset headers together can create duplicate macro definitions or silently use offsets for the wrong ASIC generation.

## Unresolved Cross-Chunk References

- The `gc_gfxudec` address-block comment and base address appear before this chunk at lines 7144-7145. This chunk inherits that block until `gc_cprs64dec` starts at line 7738.
- `regVGT_TF_RING_SIZE_BASE_IDX` at line 7493 is visible, but its paired `regVGT_TF_RING_SIZE` offset is before the requested range.
- Earlier `gc_gfxudec` registers in the same logical block, including preceding CP/GRBM/VGT/GE setup registers, are outside this chunk.
- The `gc_grtavfs_grtavfs_dec` block continues after line 9943 with the `_BASE_IDX` for `regGRTAVFS_RTAVFS_WR_DATA` and additional `GRTAVFS` registers such as read-data, control/status, target frequency/voltage, reset, PSM, and clock controls.
- The following `gc_grtavfs_se_grtavfs_dec` block, later register blocks, and the final include-guard `#endif` are outside this chunk.
- Bit-level semantics, reset defaults, read/write side effects, status-poll meanings, and reserved-bit rules require the matching shift/mask and default headers plus consumer code; they cannot be derived from this offset slice alone.


### chunk_cad84ef641f9_0005 lines 9944-12094

# Chunk Research: chunk_cad84ef641f9_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 9944-12094

## Scope

This chunk is the final register-offset portion of the generated-style GC 11.0.3 ASIC header. It contains only preprocessor constants and address-block comments: no C functions, structs, enums, storage definitions, or executable logic.

Within this line range there are 2,079 `#define` entries: 1,217 register/index offset symbols plus 862 companion `_BASE_IDX` symbols. Most direct MMIO-style `reg*` offsets in this chunk use `_BASE_IDX 1`; the later indirect `ix*` namespaces do not define companion base-index macros.

The range starts inside the previous chunk's `gc_grtavfs_grtavfs_dec` address block, then defines complete blocks for:

- `gc_grtavfs_se_grtavfs_dec`, base `0x3ad00`
- `gc_grtavfsdec`, base `0x3ac00`
- `gc_hypdec`, base `0x3e000`
- `gc_cphypdec`, base `0x3e000`
- `gc_grbm_hypdec`, base `0x3e800`
- `gc_gcvmsharedhvdec`, base `0x3ea00`
- `gc_rlcdec`, base `0x3b000`
- `gc_rlcsdec`, base `0x3b980`
- `gc_pfvfdec_rlc`, base `0x2a600`
- `gc_pwrdec`, base `0x3c000`
- `gc_pspdec`, base `0x3f000`
- `gc_gfx_imu_gfx_imudec`, base `0x38000`
- `gc_gfx_imu_gfx_imu_pspdec`, base `0x3fe00`
- `gccacind`, `secacind`, `grtavfsind`, and `sqind`, all declared with base `0x0` because they are indirect index namespaces

## API Surface

The API exposed by this chunk is the macro namespace consumed by AMDGPU GC 11.0.3 driver code and associated generated mask/shift headers. Callers are expected to use names such as `regRLC_CNTL`, `regRLC_CNTL_BASE_IDX`, `regGFX_IMU_C2PMSG_0`, or `ixSQ_WAVE_STATUS` when constructing register accesses through AMDGPU register helpers.

Major public macro groups:

- GRTAVFS direct and SE register windows: `regGRTAVFS_*`, `regGRTAVFS_SE_*`, and `regRTAVFS_*` expose RTAVFS register-address/data/control/status, target frequency/voltage, soft reset, power-state-machine, and clock-control offsets.
- Hypervisor and virtualization-facing registers: `regRLC_GPU_IOV_*`, `regRLC_HYP_*`, `regRLC_RLCV_*`, `regRLC_GPU_IOV_SDMA*_STATUS`, and `regRLC_GPU_IOV_SDMA*_BUSY_STATUS` expose GPU IOV scheduling, VF enable/mask/status, doorbell, interrupt, scratch, firmware checksum, SRAM/IRAM/DRAM, and SDMA status offsets.
- Command processor hypervisor aliases: `regCP_HYP_*`, `regCP_PFP_*`, `regCP_ME_*`, `regCP_MEC_*`, `regCP_MES_*`, and RS64/MEC base-bound pairs expose microcode address/data/checksum and instruction/data base/bound registers. Several names intentionally alias the same numeric offset, for example hypervisor and non-hypervisor names for PFP/ME/MEC ucode access.
- GRBM and VM shared hypervisor registers: `regGRBM_*` and `regGCMC_VM_FB_SIZE_OFFSET_VF0` through `VF15` expose security-remap/cookie/CAM-style access and per-VF framebuffer size offset registers.
- RLC primary block: `regRLC_*` under `gc_rlcdec` covers RLC control/status, timers, interrupts, clock counters, doorbells, power-gating and clock-gating controls, WGP status, SERDES, GPM/SRM/SPM, general scratch registers, residency counters, IH client status, XT core, SMU command mailbox, and IMU bootload/reset-vector offsets.
- RLC secure/RLCS block: `regRLC_RLCS_*` covers RLCS decode start/end, exception registers, CG/DS/IOV status, bootload state, power-brake controls, general and auxiliary registers, GCR data/status, IMU/RLC message registers, telemetry, and the RLCS-specific decode end marker.
- PF/VF RLC block: `gc_pfvfdec_rlc` exposes a smaller PF/VF-facing subset including `regRLC_SAFE_MODE`, SPM registers, CSIB address/length, CP scheduler/EOF interrupt registers, and spare interrupt registers.
- Power/clock block: `gc_pwrdec` exposes `regCGTT_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, `regTA_CGTT_CTRL`, `regDB_CGTT_CLK_CTRL_0`, `regCB_CGTT_SCLK_CTRL`, and related GL/CH/GUS clock-gating controls.
- PSP-visible block: `gc_pspdec` exposes CP DM index address/data pairs, CPG/CPC PSP debug registers, GRBM security/CAM registers, and `regRLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU block: `regGFX_IMU_*` exposes 48 C2P mailbox registers, message flags/access controls, MP1/RLC mutex and command/status registers, SOC access registers, telemetry, scratch registers, GTS offsets, PIC/IH interrupt controls, clock/reset/power controls, DPM counters, RLC RAM window, timers, fuse control, D-RAM access, and IH gasket control.
- GFX IMU PSP block: bootloader address/size and I-RAM address/data registers for PSP-side access to IMU/RLC bootload state.
- Indirect CAC/RTAVFS/SQ namespaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixRTAVFS_REG*`, and `ixSQ_*` provide indices used behind an indirect-index/data access path rather than direct MMIO offsets.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual and preprocessor-level:

1. Address-block comments document the hardware address-space grouping.
2. Each direct register has a `reg...` macro followed by a `reg..._BASE_IDX` macro where present.
3. Indirect index blocks define `ix...` constants without `_BASE_IDX`.
4. The file closes with `#endif` after `sqind`, so this chunk includes the terminating include guard from the full header.

Driver control flow using these macros lives outside this file. The names imply common hardware access sequences, for example address/data indirect register pairs (`*_ADDR` plus `*_DATA`), command/status pairs (`*_COMMAND`, `*_STATUS`, `*_RESPONSE`), mailbox/message pairs, and interrupt force/clear/status triplets. This header does not enforce those sequences.

## State And Data Model

The chunk models hardware state as integer offsets, not as C state. Important state domains visible here include:

- Frequency/voltage and RTAVFS state through GRTAVFS target frequency/voltage and indirect `ixRTAVFS_REG0` through `ixRTAVFS_REG194`.
- Virtualization state through RLC GPU IOV VF enable/mask, VF doorbell status set/clear, scheduler registers, active function ID, VM busy status, SDMA busy/status registers, hypervisor semaphores, and PF/VF-safe-mode registers.
- Firmware and microcontroller state through CP/RLC/IMU ucode address/data/checksum, IRAM/DRAM/SRAM address/data windows, bootloader address/size, reset vector, and microcontroller status/control registers.
- Power-management state through RLC power gating, dynamic/static PG status, WGP status/read masks, residency counters, CGTT/ICG clock controls, DPM counters, power-brake controls, and IMU power/reset/isolation controls.
- Interrupt and synchronization state through RLC, RLCS, SPM, GFX IH, IMU PIC/IH, doorbell, semaphore, mutex, spare interrupt, and EOF interrupt registers.
- Debug/performance state through SPM, CAC accumulator indices, fixed-pattern perf counters, SQ wave debug/status indices, telemetry, scratch registers, and GRBM/PSP debug registers.

The numeric values are register offsets already normalized to the convention used by AMDGPU register helpers. The base-address comments are documentation for hardware blocks; the emitted `reg*` offsets are what consumers normally compile against.

## Dependencies

This header depends on the full include guard and earlier/later register-generation context outside this chunk. It has no `#include` directives in the researched lines.

External users likely depend on:

- AMDGPU register access helpers/macros that combine `reg*` offsets with `_BASE_IDX` values.
- Companion mask/shift headers for fields inside the registers, because this file only gives offsets.
- Generated ASIC register naming conventions shared across other `gc_11_0_*_offset.h` variants.
- Hardware documentation or generated source data that defines the meaning of each register field and the correct ordering of command/status operations.

The indirect `ix*` symbols depend on separate selector/data MMIO registers not fully described by the indirect blocks themselves. For example, `ixRTAVFS_REG*`, `ixGC_CAC_*`, and `ixSQ_WAVE_*` require the proper indirect access mechanism chosen by the caller.

## Risks

- Generated header risk: manual edits can silently break ABI-like compile-time contracts with driver code. A wrong hex offset or missing `_BASE_IDX` macro may compile but drive the wrong hardware register.
- Alias risk: several CP, GRBM, and RLC names intentionally share numeric offsets. Deduplication or "cleanup" could remove meaningful semantic aliases used by different code paths.
- Access-domain risk: direct `reg*` offsets and indirect `ix*` indices are mixed in one file. Treating an `ix*` index as a direct MMIO offset, or vice versa, would be a serious access bug.
- Privilege/security risk: many registers are hypervisor, VF/PF, PSP, secure, or firmware-loading related. Incorrect use can affect virtualization isolation, firmware boot, secure register access, or reset behavior.
- Sequencing risk: address/data, command/status, force/clear, and mailbox pairs imply ordering and polling requirements that are not encoded here.
- Boundary risk: this chunk starts mid-address-block and ends the file. A merged report must combine this with the previous chunk for the complete `gc_grtavfs_grtavfs_dec` block and with header-level context for the opening include guard and license/provenance.
- Numeric-gap risk: some sequences intentionally skip offsets, such as `ixRTAVFS_REG188` being absent while `REG187` and `REG189` are present. Filling gaps mechanically would be wrong without source-generation evidence.

## Unresolved Cross-Chunk References

- Lines 9944-9963 are the tail of `gc_grtavfs_grtavfs_dec`, whose address-block comment and initial `regGRTAVFS_*` definitions are above this chunk. The previous chunk must supply the beginning of that block.
- The include guard start, copyright/license header, and file-generation provenance are outside this chunk; only the closing `#endif` is visible here.
- Field-level meanings for every register are unresolved in this offset-only header and must be read from companion mask/shift headers or generated register specifications.
- The actual C call sites using these macros are outside this file. This chunk cannot determine which offsets are live, deprecated, firmware-only, or only used under specific ASIC/IP versions.
- The indirect access mechanism for `gccacind`, `secacind`, `grtavfsind`, and `sqind` is not defined in these lines. Consumers need cross-references to the selector/data registers and helper functions that access those index spaces.

