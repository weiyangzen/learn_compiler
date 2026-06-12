# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_710c31e886d8_0001: lines 1-2489
- chunk_518ad641a31b_0002: lines 2490-4985
- chunk_59c11ddf9a4e_0003: lines 4986-7464
- chunk_fd84e48d1f7d_0004: lines 7465-9919
- chunk_1ce651d62035_0005: lines 9920-11685

## Synthesized Findings

### chunk_710c31e886d8_0001 lines 1-2489

# Chunk Research: chunk_710c31e886d8_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`
Line range: 1-2489

## Scope

This chunk is the beginning of the generated GC 11.0.0 register-offset header used by AMDGPU DRM code. It contains the copyright/license prologue, opens the `_gc_11_0_0_OFFSET_HEADER` include guard, and defines register offset macros plus paired `_BASE_IDX` macros for several graphics core address blocks.

The chunk contains preprocessor constants only. There are no C functions, structs, enums, inline helpers, executable branches, loops, or runtime state mutations.

## APIs and Exposed Constants

The public API surface is the macro namespace exported by the header:

- Include guard: `_gc_11_0_0_OFFSET_HEADER`.
- Register offset macros of the form `reg<REGISTER_NAME>`.
- Register base-index macros of the form `reg<REGISTER_NAME>_BASE_IDX`.

Each register macro maps a symbolic AMD GPU register name to a numeric offset. Each `_BASE_IDX` macro maps the same register to an address-space/base-table index used by AMDGPU register access helpers. In this chunk, most normal GC/MMIO blocks use base index `0`, while SDMA hypervisor and SDMA performance blocks use base index `1`.

Address blocks visible in this range:

- `gc_sdma0_sdma0dec`, base address comment `0x4980`, defining SDMA0 core/status/control registers and SDMA0 queue 0-7 register groups.
- `gc_sdma0_sdma1dec`, base address comment `0x6180`, defining the analogous SDMA1 core/status/control registers and SDMA1 queue 0-7 register groups.
- `gc_sdma0_sdma0hypdec`, base address comment `0x3e200`, defining SDMA0 microcode and F32 control registers with `_BASE_IDX` `1`.
- `gc_sdma0_sdma1hypdec`, base address comment `0x3e280`, defining SDMA1 microcode and F32 control registers with `_BASE_IDX` `1`.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`, base address comments `0x37880` and `0x378b0`, defining SDMA performance-counter configuration/select registers.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`, base address comments `0x35980` and `0x359b0`, defining SDMA performance-counter result registers.
- `gc_grbmdec`, base address comment `0x8000`, defining GRBM control/status/reset/trap/scratch and related registers.
- `gc_cpdec`, base address comment `0x8200`, defining command processor debug/status/stall/busy, ring read-pointer, queue threshold, command-index/data, and privilege-violation registers.
- `gc_padec`, base address comment `0x8800`, defining primitive assembler / geometry / frontend status, QoS, UTCL1, shader-array, and pipe-control registers.
- `gc_sqdec`, base address comment `0x8c00`, defining shader queue/config/debug/watch/indirect-command registers.
- `gc_shsdec`, base address comment `0x9000`, defining shader/SPI/SX debug, lifetime, load-balancing, active-wave, and trap-screen registers.
- `gc_tpdec`, base address comment `0x9400`, defining texture data/address status, DSM, control, and scratch registers.
- `gc_gdsdec`, base address comment `0x9700`, defining global data share config/status/fault/EDC/DSM registers.
- `gc_rbdec`, base address comment `0x9800`, defining depth/color backend debug, stutter, FIFO, cache, DCC, address config, and backend-map registers.
- `gc_gceadec`, base address comment `0xa800`, beginning graphics core memory/IO arbitration map, priority, urgency, and combine-flush register definitions.

The chunk has 2397 `#define` lines in total, including the include guard and register/base-index pairs.

## Control Flow

There is no runtime control flow. The only compile-time control structure is the include guard:

- `#ifndef _gc_11_0_0_OFFSET_HEADER`
- `#define _gc_11_0_0_OFFSET_HEADER`

The guard is opened in this chunk but not closed within the line range. Consumers rely on later chunks of the same file to provide the matching `#endif`.

## State and Data Model

The file models hardware state indirectly by assigning stable symbolic names to MMIO/register offsets. It does not allocate or modify software state.

The strongest repeated data pattern is the SDMA queue layout:

- SDMA0 and SDMA1 each define queue groups `QUEUE0` through `QUEUE7`.
- Each queue group repeats ring-buffer registers (`RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`).
- Each group repeats indirect-buffer registers (`IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`).
- Each group repeats scheduling, doorbell, context-save, preemption, polling, AQL, minor-pointer, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL` registers.

The two SDMA engines are structurally mirrored, with SDMA1 offsets shifted upward from SDMA0. This makes the chunk easy for generated-code consumers to index by engine and queue, but the header itself exposes only individual macros rather than arrays or formulas.

## Dependencies

Direct dependencies are minimal:

- Standard C preprocessor support for `#ifndef` and `#define`.
- Include ordering in users that need these symbolic offsets.
- AMDGPU register access helpers elsewhere in the driver that interpret `reg...` offset macros and `_BASE_IDX` values.
- Companion generated headers for the same ASIC generation that provide bit masks, shifts, or field definitions. This file supplies offsets only.

The comments naming address blocks and base addresses are informational. The actual values used by C compilation are the macro values.

## Risks and Edge Cases

- Generated-header correctness is critical. A wrong numeric offset or `_BASE_IDX` can make driver code access the wrong hardware register, causing GPU hangs, failed initialization, invalid telemetry, or subtle corruption.
- Register names are globally exposed preprocessor symbols. Collisions are possible if another included header defines the same macro name differently. This is especially visible for generic names such as `regCHICKEN_BITS`, `regGB_ADDR_CONFIG`, and aliases such as `regCP_RB0_RPTR` and `regCP_RB_RPTR` sharing the same offset.
- The SDMA queue definitions are highly repetitive. Manual edits would be error-prone; this file should be treated as generated data and regenerated from the authoritative register database where possible.
- The `_BASE_IDX` value is part of the address calculation contract. Base index `0` versus `1` must match the register access path used by consumers.
- This chunk ends inside the `gc_gceadec` address block, after `regGCEA_IO_WR_COMBINE_FLUSH_BASE_IDX`. Additional GCEA registers and the include-guard closing directive are outside this chunk.

## Unresolved Cross-Chunk References

- The matching `#endif` for `_gc_11_0_0_OFFSET_HEADER` is not in this line range.
- The `gc_gceadec` block continues after line 2489; later GCEA IO/memory arbitration registers are outside this chunk.
- Bitfield semantics for these registers are not present here and should be resolved in companion mask/shift headers, likely adjacent generated GC 11.0.0 headers.
- Runtime users of these macros are outside this file. Callers that pair `reg...` and `reg..._BASE_IDX` with AMDGPU read/write helpers must be reviewed in implementation chunks, not inferred from this offset table alone.


### chunk_518ad641a31b_0002 lines 2490-4985

# Chunk Research: chunk_518ad641a31b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, lines 2490-4985.

## Scope

This chunk is a generated AMD GPU GC 11.0.0 register-offset header fragment. It contains only preprocessor constants: one `reg*` offset macro for each register and a matching `reg*_BASE_IDX` macro identifying the register aperture/base index. There are no functions, structs, enums, or executable statements.

The range starts in the middle of `gc_gceadec`, then covers complete address blocks for GCEA, SPI, RMI, PMM, UTCL1, GCVM/GCVML2, shader, command processor, TCP, and GDS decode regions. It ends in the early part of `gc_gusdec`.

## APIs and Entry Points

The public API in this chunk is the set of generated macros:

- `regNAME` gives a register offset value, for example `regGCVM_L2_CNTL 0x15bc`, `regSPI_SHADER_PGM_RSRC4_PS 0x19a1`, `regCP_HQD_DEQUEUE_STATUS 0x1fe8`, and `regGDS_MEMORY_CLEAN 0x211f`.
- `regNAME_BASE_IDX` gives the base-index selector used by AMDGPU register access helpers. Most blocks in this range use base index `0`; hypervisor/large-aperture blocks such as `gc_rmi_rmidec` and `gc_gusdec` use base index `1`.
- Address-block comments provide the hardware decode grouping and base address, such as `gc_gcvml2vcdec` at `0xa3a0`, `gc_shdec` at `0xb000`, `gc_cppdec` at `0xc080`, and `gc_gdspdec` at `0xcc00`.

Consumers include this header and pass these macros into AMDGPU/MMIO helper layers together with companion `*_sh_mask.h` bitfield definitions. This file does not expose field masks, access permissions, reset values, or programming sequences.

## Register Blocks Covered

- Lines 2490-2539 finish the previous `gc_gceadec` block with 24 GCEA arbitration/priority/SDP reserve offsets from `regGCEA_IO_GROUP_BURST` through `regGCEA_SDP_VCC_RESERVE1`.
- Lines 2540-2579 define `gc_gceadec2` at base `0x9c00`: GCEA misc, latency sampling, MAM, EDC, DSM, GL2C crossbar credit/burst, probe, error-status, and misc2 registers.
- Lines 2580-2589 define `gc_gceadec3` at base `0x9dc0`: GCEA RRET memory reserve, EDC count 3, and SDP enable.
- Lines 2590-2597 define `gc_spipdec2` at base `0x9c80`: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`.
- Lines 2598-2659 define `gc_rmi_rmidec` at base `0x2e200`: RMI general control/status, subblock status, crossbar, UTC/UTCL1, formatter, scoreboard, clock, spare, and `CC_RMI_REDUNDANCY` registers.
- Lines 2660-2671 define `gc_pmmdec` at base `0x9f80`: GCR PIO and PMM control/status registers.
- Lines 2672-2681 define `gc_utcl1dec` at base `0x9fb0`: UTCL1 control, ALOG, and status.
- Lines 2682-3635 define the GC virtual-memory and L2-TLB related PF/VC/performance/HV/PSP blocks. These include GCMC aperture and FB location registers, GCVM context control and page-table registers, L2 cache/TLB control, fault status/address/client ID, walker controls, perf counters, per-VMID/PFVF cache fragment sizes, hypervisor VF FB size offsets, and PSP translation-bypass/fault-control windows.
- Lines 3636-4083 define `gc_shdec` at base `0xb000`: shader/SPI program resource, barycentric, LDS, scratch, user-data, debug, trap, wave-save, CU enable, performance, and reserved shader registers.
- Lines 4084-4553 define `gc_cppdec` at base `0xc080`: command processor/CPC/CPG/CPF offsets for CU masks, GDS/VMID state, MEC/ME/queue status, interrupts, preemption, traps, performance counters, queue thresholds, DMA, HQD-related status, and graphics control.
- Lines 4554-4591 define `gc_spipdec` at base `0xc700`: SPI arbitration, GPR management, barrier, WCL, debug, probe mux, and compute wavefront context-save controls.
- Lines 4592-4733 define `gc_cpphqddec` at base `0xc800`: CP HQD/queue descriptor offsets for UTCL1, persistent state, IB control, dequeue/request/status, queue doorbells, EOP/RPTR/WPTR, VMID, PQ/RB bases, atomic/preemption, context-save, and debug/status registers.
- Lines 4734-4761 define `gc_tcpdec` at base `0xca80`: TCP watchpoint address/mask/control registers for watchpoints 0-3.
- Lines 4762-4937 define `gc_gdspdec` at base `0xcc00`: GDS per-VMID base/size, GWS per-VMID allocation, OA per-VMID allocation, GWS/OA reset, compute max wave ID, context-switch status/counters, and memory-clean registers.
- Lines 4938-4985 start `gc_gusdec` at base `0x33000`: GUS IO read/write combine flush, age rate/coefficient, queuing, fixed priority, urgency coefficient/mode, and the beginning of quantized priority controls through `regGUS_IO_RD_PRI_QUANT1_PRI1`.

## Control Flow

There is no runtime control flow. Ordering is the generated hardware register order within each address block. The sequence matters only as documentation of the hardware decode layout and for generated-name consistency; the C preprocessor does not impose initialization or access order.

Driver control flow that uses these offsets is external. Typical external users will select a register by macro name, combine the offset with `BASE_IDX`, and call register read/write helpers. Hardware-visible effects such as queue updates, VM fault handling, GDS reset, or shader trap configuration occur only when those external call sites perform MMIO operations.

## State

The chunk describes hardware state addressability rather than owning software state:

- GCEA/GUS state covers IO client grouping, read/write priority aging, fixed priority, urgency, quantization, SDP credits/reserves, and arbitration knobs.
- RMI/UTCL1/GCUTC/GCUTCL2 state covers request routing, demuxing, xbar and scoreboard control, L1/L2 translation-cache controls, fault-status reporting, and translation-bypass/fault-control registers.
- GCMC/GCVM/GCVML2 state covers GPU memory aperture and frame-buffer mapping, virtual-address context controls for contexts 0-15, page-table base/end/start address registers, VMID/PFVF PTE-cache fragment size controls, L2 cache/TLB policy, walker credit/safety controls, and VM fault address/status/client metadata.
- SH/SPI state covers shader program resource registers, user data mappings, LDS and scratch controls, trap/debug state, CU enable/masking, wave/context-save controls, and SPI arbitration/probe/debug controls.
- CP/CPC/CPG/CPF/HQD state covers command processor queues, doorbells, IBs, MQD/HQD state, dequeue and EOP pointers, VMID assignment, preemption, interrupts, trap/debug, DMA, performance counters, and queue scheduling/status controls.
- TCP state covers four watchpoint slots.
- GDS state covers per-VMID GDS base/size, GWS and OA allocations, reset masks/actions, context-switch counters, and memory-clean signaling.

## Dependencies

This fragment depends on the AMDGPU generated-register ecosystem:

- Companion mask/shift headers, especially `gc_11_0_0_sh_mask.h`, are needed to address fields inside these registers.
- Register access helpers elsewhere in the driver are needed to interpret `BASE_IDX`, select the correct MMIO aperture, and preserve reserved bits during writes.
- Hardware programming order is external. This header gives offsets only; it does not state which registers are read-only, write-one-to-clear, volatile, privileged, PF-only, VF-visible, or context-switched.
- The naming contract is generated and stable by convention: `reg` prefix for offsets, `_BASE_IDX` suffix for aperture selection, and address-block comments for decode regions.
- Several blocks correspond to virtualization/security surfaces (`PF`, `VC`, `HV`, `PSP`, `PFVF` naming in macros). Correct use depends on driver code that knows the active function level and firmware-mediated access policy.

## Risks and Edge Cases

- The range starts mid-block. The address-block comment for the initial GCEA macros is outside this chunk at line 2426, so this report infers those first 24 macros are the tail of `gc_gceadec`.
- The range ends mid-block. `gc_gusdec` continues after line 4985, so the GUS priority/quantization register set is incomplete here.
- Offset values are not full physical addresses by themselves. They must be interpreted with the generated base index and the driver MMIO base tables. Treating `0x15bc` or `0x20a0` as absolute addresses would be wrong.
- Many blocks expose registers with likely side effects: VM fault status/control, queue dequeue/request/status, doorbells, preemption, GDS reset/memory clean, TCP watchpoints, shader trap/debug, and priority arbitration registers. This header does not encode safe access ordering or read/modify/write requirements.
- Repeated per-context and per-VMID register runs are easy to mishandle with hand-written loops. The header includes explicit context 0-15 and VMID 0-15 names, but some neighboring groups have sparse gaps or nonuniform suffixes.
- Virtualization-sensitive registers in PF/HV/PSP/PFVF-adjacent ranges may not be legal from every execution context even though the macros are globally visible to C code.
- Generated macro drift is hard to catch by local inspection because this file has thousands of near-identical defines. Any manual change to one offset or base index can silently misprogram hardware.

## Unresolved Cross-Chunk References

- Previous lines contain the start of `gc_gceadec`, including the address-block comment and earlier GCEA IO client-map/combine-flush offsets immediately before line 2490.
- Later lines continue `gc_gusdec` after `regGUS_IO_RD_PRI_QUANT1_PRI1`, including the rest of the GUS priority quantization and subsequent register groups.
- Field-level semantics for every offset in this chunk are unresolved without the companion mask/shift header.
- Actual call sites that read/write these registers are outside this chunk, so access permissions, lock/context requirements, interrupt interactions, firmware dependencies, and reset sequencing remain cross-file concerns.
- The per-file merged report should reconcile this chunk with surrounding chunks to avoid treating the initial GCEA tail or final GUS start as complete address blocks.


### chunk_59c11ddf9a4e_0003 lines 4986-7464

# Chunk Research: chunk_59c11ddf9a4e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`  
Line range: 4986-7464

## Scope and Purpose

This chunk is a generated AMD GC 11.0.0 register-offset header segment. It contains only C preprocessor `#define` constants for register offsets and paired `_BASE_IDX` constants. There are no functions, structs, enums, executable statements, include directives, or include-guard logic visible in this line range.

The chunk begins in the tail of a prior `GUS` address block, enters a large `gc_gfxdec0` graphics-register decode block, covers several PF/VF and PF-only virtualization/power/debug decode blocks, covers a large `gc_gfxudec` user/data-facing graphics block, and ends just after the start of `gc_cprs64dec`. The visible range defines 1204 register-offset macros and 1203 `_BASE_IDX` macros; the final line defines `regCP_MES_SCRATCH_INDEX` without its paired `_BASE_IDX`, which must appear in the next chunk.

## APIs

The exported API is a macro namespace consumed by AMDGPU register-access code:

- Register offset macros follow `reg<REGISTER_NAME> 0xNNNN`. The numeric value is the register's offset within the address block's register space as generated for GC 11.0.0.
- Base-index macros follow `reg<REGISTER_NAME>_BASE_IDX 1`. In this chunk all visible paired base-index constants are `1`, which lets existing AMDGPU register helper macros select the correct base-address table entry for this generated block.
- Address-block comments provide the hardware register window context. They are not C APIs, but they are the only local metadata tying groups of `reg*` names to base addresses such as `gc_gfxdec0` at `0x28000`, `gc_gfxudec` at `0x30000`, and `gc_cprs64dec` at `0x32000`.

Visible register families include:

- Tail of a prior `GUS` block: DRAM/IO priority quantum controls, SDP arbitration/reserve/request controls, GUS misc/error/latency registers, L1 channel/subarray counters, and write-response FIFO control.
- `gc_gfxdec0`: DB depth/stencil state, PA scissor/viewport/window/clip state, CB color target state, SX/CB/DB/TA base addresses, VGT state and counters, GE/PA/VGT control registers, SPI shader interpolation/resource controls, SQ thread trace/debug/performance controls, and graphics context state registers.
- PF/VF windows: minimal CP/GRBM controls, PA VRS/binning/enhancement controls, and SQ runtime/debug/shader TBA/TMA controls.
- PF-only windows: CP debug/fetcher controls, CP HPD/ROQ status aliases, DIDT/EDC throttling controls, SPI debug/resource controls, TCP invalidate/debug controls, GDS restore controls, UTCL1/GCRD disable and credit controls, PMM/GCR controls, SEDC overrides, GC CAC/EDC/throttle/weight registers, and SPI per-CU resource reservation registers.
- `gc_gfxudec`: CP EOP/fence/stat counter registers, scratch registers, CP append/atomic/preop registers, CP DMA/register-memory wait/semaphore controls, CP queue/pipe status and control registers, additional PA/DB/TA/GDS/SPI user-visible state, occlusion counters, stream-output counters, GDS atomic/OA/GWS controls, and SPI attribute-ring/configuration controls.
- Start of `gc_cprs64dec`: CP MES program-counter, trap-vector aliases, control, pipe priority, header dump, interrupt enable, interrupt status, and scratch-index registers.

Some names intentionally alias the same offset. Visible examples include `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` at `0x1821`, `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` at `0x2048`, `regCP_APPEND_DATA` and `regCP_APPEND_DATA_LO` at `0x205a`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO` plus their high-word variants at `0x2801`/`0x2802`. These aliases are part of the generated hardware naming surface, not duplicate C definitions of the same macro name.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time substitution of register names with numeric constants.

The practical control flow exists in consumers outside this file. Driver code includes this header, selects a register macro, combines it with an access helper such as an MMIO read/write or packet register-write path, and the helper uses the offset plus `_BASE_IDX` to address the correct hardware register window. This chunk does not validate ordering, access permissions, context requirements, power state, or whether a register belongs to PF-only, PF/VF, privileged, or user-visible paths.

The address-block sequence in the file is data-like rather than executable. The comments group offsets by generated hardware decode block:

- Current chunk starts before a visible address-block header, so lines 4986-5147 are unresolved tail content from the previous chunk's block.
- `gc_gfxdec0` spans lines 5148-6189 in this chunk.
- Small PF/VF and PF-only blocks span lines 6190-6425.
- `gc_pfonly_gccacdec` spans lines 6426-6775.
- `gc_pfonly2_spidec` spans lines 6776-6843.
- `gc_gfxudec` spans lines 6844-7431.
- `gc_cprs64dec` begins at line 7432 and continues beyond the requested range.

## State and Data Model

This chunk does not allocate or mutate C state. Its state model is a generated map from symbolic register names to hardware offsets.

Each logical register normally has two macros: the offset and a `_BASE_IDX`. Consumers need both pieces when using AMDGPU's generated register-access helpers. The offset alone identifies the register within the ASIC register namespace; `_BASE_IDX` selects the base aperture used by generated access macros and base-address tables.

The register data model is heterogeneous because it covers many GPU subsystems:

- Graphics pipeline state registers expose DB/CB/PA/VGT/SPI/SQ controls and counters for render targets, depth/stencil, scissor/viewports, primitive assembly, shader processor setup, thread trace, and performance statistics.
- Queue, fence, wait, semaphore, DMA, and append registers in the `CP` family model command processor state and synchronization interfaces.
- `GDS` registers model global data share direct reads/writes, burst operations, atomics, GWS resources, ordered append, stream-output counters, and primitive counters.
- `GC_CAC`, `SE*_CAC`, `EDC`, `PCC`, `PWRBRK`, and `DIDT` registers model clock/power/current accounting, throttling, hysteresis, and stall-pattern configuration.
- PF/VF and PF-only blocks signal virtualization boundaries. Their names indicate that some offsets are meant for physical-function-only control paths while others are exposed in PF/VF contexts.

The generated header does not include bit masks or field shifts. Those usually live in sibling `*_sh_mask.h` headers. Code that needs to compose field values must combine this offset header with the corresponding shift/mask header or with packet/register helper definitions elsewhere.

## Dependencies

Direct dependencies are limited to the C preprocessor. The chunk does not include other headers and does not reference C types, functions, variables, or macros defined elsewhere.

Important external dependencies are implicit:

- AMDGPU register-access helpers depend on the `reg*` and `reg*_BASE_IDX` naming convention used across generated ASIC register headers.
- Sibling generated headers for GC 11.0.0, especially shift/mask headers, provide field-level definitions for many of these offset-only registers.
- Driver source under `drivers/gpu/drm/amd/amdgpu/` and related AMD display/PM/debug code may include this header directly or indirectly through generation-specific register header aggregators.
- Hardware/firmware contracts define which registers are readable, writable, privileged, indexed, shadowed, context-switched, or safe to access during suspend, reset, virtualization, and runtime power-management states.

The comments naming address blocks and base addresses are generated metadata. They must remain synchronized with the register-offset values and any base-address table used by the AMDGPU access layer.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants encode GC 11.0.0 register addresses directly; an incorrect offset or base index can make driver code read or write the wrong register. Failures could appear as GPU hangs, rendering corruption, failed queue scheduling, broken fences, bad power throttling, debug-register side effects, or virtualization isolation problems.

Aliases require careful handling in search, documentation, and code generation. Two symbolic names may intentionally target the same register offset for compatibility or semantic clarity. A naive duplicate-offset checker could flag valid aliases, while a broad rename could accidentally break a caller that depends on a particular semantic alias.

Privilege boundaries are visible in names but not enforced by the header. Registers under `gc_pfonly_*` should not be treated as generally safe in virtualized or guest contexts simply because the macro is visible to C code. Conversely, PF/VF-labelled blocks need consumer-side policy to determine legal access.

Many registers control synchronization, queues, memory access, performance counters, throttling, and debug/trap behavior. The header cannot prevent writes at unsafe times. Consumers must coordinate with GPU reset, clock/power gating, firmware ownership, ring quiescence, and command processor state.

The range has several chunk-boundary hazards. It starts mid-block before the visible `gc_gfxdec0` header and ends mid-`gc_cprs64dec` after an unpaired offset macro. Any complete per-file report must merge adjacent chunks before making whole-file claims about include guards, complete block boundaries, or total register coverage.

## Unresolved Cross-Chunk References

- Lines before 4986 contain the beginning of the current `GUS` address block and any macros immediately preceding `regGUS_IO_RD_PRI_QUANT1_PRI2`. The base-address comment for this tail section is not visible in this chunk.
- The full `gc_gfxdec0` block begins at line 5148 here, but its semantic field definitions are not present; related `*_sh_mask.h` chunks are needed to understand individual bitfields.
- The final visible macro, `regCP_MES_SCRATCH_INDEX`, lacks its `_BASE_IDX` partner in this chunk. The rest of `gc_cprs64dec` continues after line 7464.
- Consumer call sites that use these offsets are not visible here. Access safety, register programming order, and PF/VF policy must be resolved from AMDGPU source files and register helper layers in other chunks.
- The full file's include guard, license/header comments, prior address blocks, later address blocks, and closing `#endif` are outside this chunk.


### chunk_fd84e48d1f7d_0004 lines 7465-9919

# Chunk Research: chunk_fd84e48d1f7d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`
Line range: 7465-9919

## Scope Summary

This chunk is part of a generated AMD GC 11.0.0 register-offset header. It contains preprocessor constants only: symbolic register names mapped to numeric register offsets, plus companion `<register>_BASE_IDX` constants that select the MMIO base aperture used by AMDGPU register access helpers. There are no C functions, structs, enums, local variables, branches, or executable statements.

The requested range starts inside the `gc_cprs64dec` address block, immediately after `regCP_MES_SCRATCH_INDEX` at line 7464. Line 7465 is only that register's `regCP_MES_SCRATCH_INDEX_BASE_IDX`. The chunk then continues through the tail of CP/MES and CP/GFX RS64 offsets, several cache/shader/performance address blocks, AVFS blocks, CP hypervisor/microcode-address blocks, and the beginning of the RLC block.

Address blocks explicitly entered in this range:

- `gc_gl1dec`, base address `0x33400`.
- `gc_chdec`, base address `0x33600`.
- `gc_gl2dec`, base address `0x33800`.
- `gc_gl1hdec`, base address `0x33900`.
- `gc_perfddec`, base address `0x34000`.
- `gc_perfsdec`, base address `0x36000`.
- `gc_grtavfs_grtavfs_dec`, base address `0x3ac00`.
- `gc_grtavfs_se_grtavfs_dec`, base address `0x3ad00`.
- `gc_grtavfsdec`, base address `0x3ac00`.
- `gc_cphypdec`, base address `0x3e000`.
- `gc_rlcdec`, base address `0x3b000`.

The chunk exports 1,205 register-offset macros and 1,206 `_BASE_IDX` macros. The mismatch is expected for this chunk because the first line is the `_BASE_IDX` partner for a register whose offset macro is in the previous chunk.

## APIs And Data Surface

The API surface is entirely macro-based. Consumers include this header and refer to names such as `regCP_MES_*`, `regGL2C_*`, `regGRBM_*`, `regGRTAVFS_*`, or `regRLC_*` when issuing indexed register reads/writes through AMDGPU register accessor macros. Each normal register entry has the pattern:

- `#define regNAME 0x....`
- `#define regNAME_BASE_IDX <index>`

The offset value is a register-number style offset relative to the hardware block mapping scheme used by the AMD ASIC register infrastructure. The base-index value is `1` for all visible definitions in this chunk, including the CP/MES tail, cache/shader/performance blocks, AVFS blocks, CP hypervisor block, and RLC block. Earlier chunks in this file contain base index `0` for other address spaces, so consumers must not infer a single global base index for the whole header.

Major register families visible in the chunk:

- CP/MES control and machine-state registers: scratch, instruction pointer, machine status/cause/bad-address/IP, cycle/time/instret counters, ISA/vendor/arch/implementation/hart IDs, instruction/data-cache controls, timer compare, process quantum, doorbell controls, debug interrupt pointer, general-purpose registers, local aperture/base/mask registers, interrupt data, performance controls, and pending-interrupt state.
- CP/GFX RS64 and command-processor aperture/control registers: MEC/ME/PFP/CPC/CPF/CPG memory-base and aperture ranges, RS64 instruction/data cache base and bound registers, RS64 context/status/debug registers, trap/interrupt state, scalar register windows, and many `CP_GFX_RS64_DC_APERTURE*_{BASE,MASK,CNTL}{0,1}` triplets.
- GL1/GL1C/GL1I/UTCL1/GL1H/GL2C/GL2A cache and translation registers: DRAM burst mask, arbiter/status, GL1C UTCL0 control/status/retry, GL1A and GL1C performance counters, GL2 cache scrub/debug/test/bypass/cacheable-client controls, GL2C performance counters, GL2A debug and performance counters, GL2C/GL2A LBPM and counter selection.
- CH/CHA/CHC/CHCG/GCEA/GUS fabric/channel registers: status, clock-control and memory power controls, poison status/mask, clock-gating overrides, and channel/fabric performance counters.
- Shader and graphics front-end/per-pipe performance registers: GRBM, GE1, GE2, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, DB, CB, TCP, TA, TD, RMI, GDS, CPF, CPC, CPG, GCR, GUS, and GCEA performance-counter select, select1, lo, hi, control, status, and counter-identification registers.
- AVFS and voltage/frequency management registers: GRTAVFS control, force, fused target, droop, current, threshold, bypass, status, trap, power, debug, soft-reset, PSM, and clock-control registers, plus per-SE GRTAVFS mirrors and RTAVFS indirect address/write-data accessors.
- CP hypervisor and microcode-address aliases: PFP, ME, and MEC microcode address/data registers, instruction-cache base/control registers, MES instruction/data base and bound registers, and MEC data/instruction base/bound registers.
- RLC beginning: RLC control/status, timestamp and GPU/ref clock counters, GPM timer interrupts/control/status, legacy/normal interrupt state and clear registers, microcode control, GPM thread reset/priority/enable/cache-invalidate registers, RLCG doorbell controls/ranges/data windows, clock-gating and dynamic power-gating controls, WGP power-gating status, and the first SERDES read-index/data register pair.

Some offsets are intentionally shared by more than one macro name. Examples visible here include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO` at `0x5850`, and `regCP_MEC_DC_BASE_LO` and `regCP_MEC_MDBASE_LO` at `0x5870`. These aliases expose alternate hardware naming conventions for the same register offsets.

## Control Flow And Programming Model

There is no direct control flow in this header. The implied control flow is the register-access workflow used by AMDGPU:

1. ASIC-specific driver code includes this generated offset header, usually alongside matching shift/mask headers.
2. A driver path selects a hardware block or engine instance, chooses a symbolic `reg*` macro, and passes its offset plus base index to an MMIO or indexed-register accessor.
3. Companion shift/mask definitions, or block-specific helper code, determine which bits to program once the register address is selected.
4. Hardware consumes the register write or produces status/counter data for register reads.

The macro ordering follows generated hardware address order rather than software call order. Within repeated ranges, the pattern is regular: a register offset macro is followed immediately by its `_BASE_IDX` macro. Performance-counter families also follow predictable register layouts: select registers, select1/hi variants, low/high counter values, control/status registers, and optional ID/bins registers.

Several visible control domains are implied by names:

- CP/MES setup paths configure firmware processor state, local apertures, doorbells, interrupt data, and scratch/debug state.
- CP/GFX RS64 paths configure instruction/data memory apertures and context windows for graphics command processing.
- Performance monitoring paths program `*_PERFCOUNTER*_SELECT` registers, read `*_LO`/`*_HI` counter pairs, and use block-specific control/status registers.
- AVFS paths adjust or inspect clock/voltage control and droop/threshold state.
- RLC paths manage microcode, GPM threads, interrupts, doorbells, clock counters, clock gating, and power gating.

Because this header only names offsets, it does not encode access ordering constraints. Any required sequencing, polling, read-modify-write discipline, reset ordering, firmware loading order, or interrupt acknowledgment order is enforced by driver code and hardware documentation outside this chunk.

## State Represented

The macros identify hardware state rather than storing software state. State categories represented in this chunk include:

- Firmware-processor architectural state: MES scratch, instruction pointer, machine status, trap cause/address, interrupt-pending state, counters/timers, ISA/vendor/arch IDs, and generic-purpose registers.
- Firmware memory mapping: instruction-cache/data-cache bases, bounds, apertures, masks, local scratch/instruction apertures, RS64 DC apertures, and MEC/MES data/instruction base and bound pairs.
- Command-processor execution state: CP graphics RS64 context, status, debug, trap, interrupt, scalar register windows, PFP/ME/MEC microcode address/data access, and draw-window controls.
- Cache and fabric state: GL1/GL1C/GL2 controls/status, UTCL retry/status, cache scrub/debug/test/bypass state, channel/fabric poison and clock/power management state.
- Graphics pipeline instrumentation state: per-block performance counter selection, counter low/high values, control, status, and counter ID data for GRBM, GE, PA, SPI, PC, SQ/SQG, SX, DB, CB, TCP, TA, TD, RMI, GDS, CP subblocks, GCR, GUS, and GCEA.
- Adaptive voltage/frequency state: GRTAVFS enable/control, force values, fused target values, droop/current/threshold readings, bypass/debug/trap/power/status, PSM, soft reset, and SE-specific AVFS mirrors.
- RLC state: RLC control/status, timestamps and clock counters, GPM timers and thread controls, GPM DMA/cache-invalidate completion, interrupt status/clear, RLCG doorbell data, clock gating overrides, dynamic power-gating request/status, WGP power-gating masks, and SERDES readback index/data.

The header does not state which registers are read-only, write-only, read/write, write-one-clear, latch-on-read, or indirect-indexed. Names such as `*_STATUS`, `*_CLEAR`, `*_CNTL`, `*_ADDR`, `*_DATA`, `*_INDEX`, and `*_RD_DATA` provide clues but are not a substitute for the consuming driver logic or hardware specification.

## Dependencies

Direct dependencies are preprocessor-only:

- The include guard `_gc_11_0_0_OFFSET_HEADER` encloses this generated header.
- Consumers depend on macro names and numeric values exactly as generated. There are no included headers or local type dependencies in the visible range.
- The offsets are typically paired with generated shift/mask headers for GC 11.0.0, such as same-family `*_sh_mask.h` files, when callers need field-level packing.
- AMDGPU register accessor macros and helper functions outside this file interpret the `_BASE_IDX` constants and offset values. This chunk does not define those accessors.

Cross-file consumers are expected to include this file through AMD GPU register-definition plumbing rather than hand-maintaining address constants. The macro names are part of a generated contract: renaming or removing a macro breaks compile-time references in CP, MES, RLC, performance-monitoring, power-management, debug, and firmware-loading code that targets GC 11.0.0.

## Risks And Invariants

Key risks:

- Offset correctness is critical. A wrong numeric value can redirect an MMIO access to a different hardware register, causing firmware-load failures, hangs, incorrect performance data, broken power management, or lost interrupts.
- `_BASE_IDX` correctness is equally important. An otherwise correct offset with the wrong base index can address the wrong aperture.
- Aliased offsets must be preserved intentionally. Deduplicating `regCP_HYP_*` and non-HYP names, or `IC_BASE` and `MIBASE` aliases, could break source compatibility even though the numeric values match.
- The range starts and ends mid-address-block. A consumer treating this chunk as a complete block-level inventory would miss `regCP_MES_SCRATCH_INDEX` just before line 7465 and the continuation of RLC SERDES/RLC definitions after line 9919.
- Performance-counter families are highly repetitive. Mechanical edits risk off-by-one counter numbering, swapped `_LO`/`_HI` registers, or mismatched `SELECT`/`SELECT1` registers.
- Register names encode access semantics only informally. Code that writes status/clear/interrupt registers must use the correct hardware sequence from other sources; this header cannot prevent accidental clear or stale-status handling.
- The generated naming style includes historical or hardware-specific synonyms. Cosmetic cleanup would be unsafe unless all generated users and upstream register specs change together.

Useful invariants visible here:

- Every complete register entry inside the chunk has a following `_BASE_IDX` macro; the sole apparent orphan is the first line, which belongs to the previous line's register.
- All `_BASE_IDX` values in this range are `1`.
- Address-block comments give the hardware block and base address before newly-entered blocks.
- Register offsets generally increase within each generated block, with sparse gaps for undocumented, reserved, or separately generated registers.
- Many performance-counter groups use consistent select/value/control/status naming across hardware blocks, enabling table-driven driver code to share programming patterns.

## Unresolved Cross-Chunk References

- `regCP_MES_SCRATCH_INDEX` is defined at line 7464, just before this chunk; only its `_BASE_IDX` macro is in this report's range.
- The `gc_cprs64dec` address-block header and earlier CP/MES register definitions are in the previous chunk. This chunk only sees that block's tail.
- The RLC block starts here at line 9798 but continues after line 9919. Later RLC SERDES, power, debug, performance, and microcode-related offsets must be resolved in the next chunk.
- Field-level semantics are not available in this offset header. Bit shifts, masks, access widths, and enumerated values require companion generated shift/mask headers and hardware documentation.
- Runtime users are outside this chunk. The report identifies the offset API surface but does not prove which AMDGPU paths read or write each register.
- Address-block base comments alone do not describe how `_BASE_IDX` maps to physical MMIO bases. That mapping is provided by AMDGPU register-access infrastructure elsewhere in the driver.


### chunk_1ce651d62035_0005 lines 9920-11685

# Chunk Research: chunk_1ce651d62035_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`  
Line range: 9920-11685

## Scope

This chunk is the final portion of the generated GC 11.0.0 register-offset header. It exposes preprocessor constants for multiple graphics-core register address blocks, ending the header at line 11685. The definitions are data-only: each direct MMIO-style `reg*` symbol is paired with a `*_BASE_IDX`, while indirect-register `ix*` symbols carry only an index value.

Major address blocks visible here:

- Continuation of an RLC register block from the prior chunk, covering RLC SERDES, GPM/SPM, SRM, RLCV/RLCP doorbells, SPP profiling, residency counters, interrupt-handler status, SPM delay indirect access, LX6/XT core control, SMU/RLC command mailboxes, and IMU bootload controls.
- `gc_rlcsdec`, base address `0x3b980`, covering RLCS decode, deep-sleep/power-gating, CP/SPM/SDMA interrupt controls, bootload status, general/auxiliary registers, IMU messaging/RAM windows, GCR data/status, and decode end.
- `gc_pfvfdec_rlc`, base address `0x2a600`, exposing PF/VF-facing RLC safe mode, SPM setup, CSIB address/length, CP scheduler/EOF interrupts, and spare interrupt registers.
- `gc_pwrdec`, base address `0x3c000`, exposing CG/ICG/CGTT clock-gating and TCC-disable offsets for many graphics units.
- `gc_hypdec`, base address `0x3e000`, exposing hypervisor/virtualization registers such as secure GRBM selectors, VF enable/masks, SDMA status, RLCV timers, GPU IOV scheduler/config/status registers, hypervisor semaphores, ucode checksum/data windows, scratch windows, pipe steering, and user-visible graphics configuration.
- `gc_pspdec`, base address `0x3f000`, exposing PSP/debug/secure access offsets for CP DM index windows, CPG/CPC debug, GRBM security/CAM aliases, and first firewall-violation address.
- `gc_gfx_imu_gfx_imudec`, base address `0x38000`, exposing GFX IMU C2P messages, access controls, RLC/IMU mailboxes, telemetry, scratch, GTS offsets, PIC/IH interrupt controls, clock/reset/power controls, timers, DPM counters, RAM windows, and gasket control.
- `gc_gfx_imu_gfx_imu_pspdec`, base address `0x3fe00`, exposing IMU RLC bootloader address/size and IMU instruction RAM windows.
- `gccacind`, `secacind`, `grtavfsind`, and `sqind`, all with base address `0x0`, exposing indirect register indices for CAC accounting/LUTs, SE CAC control, RTAVFS register slots, and SQ wave debug/state registers.

## APIs And Register Constants

The public interface is a large set of C macros consumed by AMDGPU register-access helpers. The direct register constants use `regNAME` numeric offsets and matching `regNAME_BASE_IDX` values. In this chunk all visible direct `*_BASE_IDX` values are `1`; consumers must pass both the offset and base index through the driver macros that translate ASIC register offsets into actual MMIO addresses.

The indirect register constants use `ixNAME` numeric indices. These are intended for indexed access paths rather than direct MMIO. Examples visible in this chunk include CAC accumulator selectors such as `ixGC_CAC_ACC_CP0`, RTAVFS slots `ixRTAVFS_REG0` through `ixRTAVFS_REG194`, and SQ wave debug indices such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_EXEC_LO`, and `ixSQ_WAVE_EXEC_HI`.

Several alias-style definitions map different symbolic names to the same offset:

- `regRLC_GPM_STAT` and `regRLC_RLCS_GPM_STAT` both resolve to `0x4e6b`.
- `regGRBM_CAM_INDEX` and `regGRBM_HYP_CAM_INDEX` both resolve to `0x5e10`.
- `regGRBM_CAM_DATA` and `regGRBM_HYP_CAM_DATA` both resolve to `0x5e11`.
- `regGRBM_CAM_DATA_UPPER` and `regGRBM_HYP_CAM_DATA_UPPER` both resolve to `0x5e12`.

These aliases are intentional ABI names for the same hardware locations, but they increase the risk that downstream code treats them as independent registers.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is implicit in how driver code sequences reads and writes through these offsets:

- Indexed windows such as `*_ADDR`/`*_DATA`, `*_INDEX_ADDR`/`*_INDEX_DATA`, and `*_RAM_ADDR_*`/`*_RAM_DATA_*` require callers to program an address or selector before transferring data.
- Doorbell groups follow range/control/status/data-low/data-high patterns for RLCV, RLCP, XT, and GFX IMU paths.
- Interrupt blocks follow control/status/info/force/clear/disable patterns, especially across GPM, PACE, RLCS CP/SPM/SDMA, GPU IOV, GFX IMU PIC, and IH registers.
- Power and residency controls follow paired control/event/reference counter layouts for power, clock, deep-sleep, ULV, PCC, and general residency.
- IMU/RLC/SMU command paths expose message, argument, response, status, mutex, and RAM-window registers that imply firmware-mediated request/response protocols outside this header.

Any real ordering, locking, polling, or timeout behavior lives in AMDGPU source files and register field headers, not in this offset header.

## State And Data Model

The chunk models hardware state by numeric offsets:

- RLC state: GPM general registers, SPM/UTCL1/UTCL2 controls and errors, SRM command/index windows, semaphores, safe modes, GPRs, clock counters, residency counters, and LX6/XT status/fault/interrupt registers.
- Virtualization state: RLCV/RLCP/XT doorbells, GPU IOV VF enable/mask/config/scheduler/VM-busy/status registers, hypervisor semaphores, SDMA status/busy slots, VF doorbell status set/clear, and ucode checksum/data access windows.
- Power-management state: CGTT, ICG, MGCG override, clock-control, power brake, deep-sleep allow/status, power residency, SMU clock request, and GFX IMU reset/power/clock/DPM/timer registers.
- Profiling/debug state: SPP shader profiling, SPM thread trace, GFX IH client state, PSP debug, firewall violation address, CAC accumulators, RTAVFS indexed registers, and SQ wave state/debug registers.
- Firmware/IMU state: IMU C2P messages, RLC-to-IMU and IMU-to-RLC mailboxes, telemetry, scratch registers, GTS offset pairs, bootloader address/size, RAM windows, mutexes, and fence logging.

The sequential register arrays encode fixed hardware layouts: e.g. `regGFX_IMU_C2PMSG_0` through `_47`, `ixRTAVFS_REG0` through `_194`, `ixGC_CAC_ACC_*` unit counters, and repeated SDMA status/busy slots. Sparse numbering and missing members are significant and must not be compacted.

## Dependencies

This header depends on the surrounding AMDGPU register-access convention:

- Direct `reg*` offsets are used with macros/functions that know the base index and register-space mapping for GC 11.0.0.
- `ix*` indices depend on indirect access helpers for address blocks like `sqind`, `gccacind`, `secacind`, and `grtavfsind`.
- Bit meanings, masks, and shifts are not defined here; they are expected in matching `*_sh_mask.h` headers or hardware documentation.
- Runtime users are in AMDGPU generation-specific code. A visible cross-file example is SQ wave dumping in `gfx_v11_0.c`, which reads `ixSQ_WAVE_*` indices through `wave_read_ind`; similar names are also used by other GFX generations.
- Firmware protocols for RLC, RLCS, IMU, SMU, PSP, PACE, and GPU IOV are external to this chunk. This file only provides numeric addresses for those protocols.

## Risks

- Generated-header churn can silently break low-level hardware access if an offset or `*_BASE_IDX` is changed without matching ASIC documentation.
- Alias registers may lead to duplicated writes or mistaken assumptions that two symbolic names represent independent hardware state.
- Indexed address/data pairs are easy to misuse: writing data before setting the address, using the wrong indirect aperture, or racing another caller can corrupt access.
- Security and virtualization registers in `gc_hypdec`/`gc_pspdec` are high impact. Incorrect writes could affect VF isolation, secure GRBM routing, firewall reporting, or privileged CAM state.
- Power/clock/reset controls are timing-sensitive. Direct register writes must respect firmware ownership, safe-mode requirements, and polling/timeouts defined elsewhere.
- Arrays with gaps or non-monotonic presentation, such as timer compare registers missing `_CMP2` and GPU IOV scheduler registers ordered `_0`, `_3`, `_1`, `_2`, should be preserved exactly.
- The header closes at line 11685. Any generated regeneration or merge conflict that drops this final `#endif` would break all include users.

## Unresolved Cross-Chunk References

- Lines before 9920 contain the beginning of the RLC address block and define earlier SERDES, power-gating, doorbell, and clock registers that this chunk continues.
- Field-level masks and shifts for every offset are outside this chunk, so register semantics cannot be fully decoded here.
- The high-level initialization, reset, power-management, interrupt, virtualization, and debug sequences that use these constants are outside this header.
- The source generator or canonical hardware register database is not present in the chunk, so the intended ownership of aliases and sparse arrays cannot be verified locally.

