# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_42ec424380e4_0001: lines 1-2516
- chunk_a01d605d67df_0002: lines 2517-4990
- chunk_f55eceea5981_0003: lines 4991-7473
- chunk_3a699fb9e7b9_0004: lines 7474-7503

## Synthesized Findings

### chunk_42ec424380e4_0001 lines 1-2516

# Chunk Research: chunk_42ec424380e4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 1-2516

## Purpose And Format

This chunk is the first part of an AMDGPU Graphics Core 9.2.1 register offset header. It is not executable C logic; it is a preprocessor API that maps generated register symbolic names to numeric register offsets and a matching `_BASE_IDX` selector.

The chunk starts with the AMD permissive license and opens the include guard `_gc_9_2_1_OFFSET_HEADER`. The guard is not closed inside this range because the source file continues through later chunks.

The dominant line shape is:

```c
#define mmREGISTER_NAME           0x....
#define mmREGISTER_NAME_BASE_IDX  0
```

Observed in this range:

- 1209 register-offset macros with names beginning `mm`.
- 1209 matching `*_BASE_IDX` macros, all set to `0`.
- Address block comments identify register decoder groups and the hardware base address for each group.
- The first visible offset macro is `mmSQ_DEBUG_STS_GLOBAL 0x0309`.
- The range ends at `mmCP_DFY_STAT 0x1021`, two register pairs into the `gc_cppdec` block.

## API Surface Visible In This Chunk

The exported API is a flat set of C preprocessor constants consumed by AMDGPU driver code and generated register access helpers. The constants provide register identifiers, not bit masks or field definitions. Bitfield details are expected to live in companion `*_sh_mask.h` or other ASIC register headers.

Address blocks visible in this chunk are:

- Initial SQ debug status aliases before any address-block comment: `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, and `mmSQ_DEBUG_STS_GLOBAL3`.
- `gc_grbmdec` at base address `0x8000`: GRBM control/status, power, soft reset, read/write error, trap, scratch, fence, and graphics-control registers.
- `gc_cpdec` at base address `0x8200`: command processor status, busy/stalled counters, MEC/ME/PFP/CE state, ring read/write pointers, queue thresholds, ROQ/STQ/MEQ stats, preemption, ucode, DMA, PFP/ME/MEC debug, GDS programming, interrupt, ring buffer, indirect-buffer, HQD, semaphore, VMID, and RLC/interrupt queue registers.
- `gc_padec` at base address `0x8800`: PA scissor/window, scan, clip, stereo, guard-band, primitive, multi-VGT, and geometry/distribution controls.
- `gc_sqdec` at base address `0x8c00`: SQ config, GPR resource management, debug state, wave execution controls, instruction decode aliases, thread-trace controls/words/tokens, shader arbiter controls, and SQC cache/debug registers.
- `gc_shsdec` at base address `0x9000`: shader stage resource and user-data registers for LS/HS/ES/GS/VS/PS plus VGT/PA/SPI shader-stage integration controls.
- `gc_tpdec` at base address `0x9400`: texture processor cache, addressing, status, performance, and debug controls.
- `gc_gdsdec` at base address `0x9700`: GDS VMID, config, atomics, memory base/size, and ordered-wave controls.
- `gc_rbdec` at base address `0x9800`: color buffer, depth buffer, blend, shader mask, render-backend debug, and backend reset/status registers.
- `gc_ea_gceadec2` at base address `0x9c00`: graphics client EA/GC address translation, VM fault, ATC/UTCL2 request, and cache invalidation controls.
- `gc_rmi_rmidec` at base address `0x9e00`: RMI/MC/RLC write-back, performance, and flush controls.
- `gc_utcl2_atcl2dec` at base address `0xa000`: ATC/VML2 status, request credit, fault debug, and clock gating controls.
- `gc_utcl2_vml2pfdec` at base address `0xa100`: VM L2 prefetch walker counters, request credits, VMID status, retry, and debug controls.
- `gc_utcl2_vml2vcdec` at base address `0xa200`: VM L2 virtual-context page table base/start/end, protection fault, context control, TLB control, walker controls, cache invalidation, PASID, VMID fault, bank select, and XNACK controls for contexts 0 through 15.
- `gc_utcl2_vmsharedpfdec` at base address `0xa590`: VM shared prefetch address, VMID, request, fault, and status controls.
- `gc_utcl2_vmsharedvcdec` at base address `0xa600`: VM shared virtual-context invalidation and protection-fault controls.
- `gc_ea_gceadec` at base address `0xa800`: graphics EA client status, performance, memory system controls, GCR, TCI/TCC/TCA/ATC/TCP/SQC/TC invalidate paths, clock gating, and debug controls.
- `gc_tcdec` at base address `0xac00`: L2/texture cache channel controls, debug counters, cache-watch registers, perf counters, and TCC state.
- `gc_shdec` at base address `0xb000`: SPI config, shader format controls, PS/VS/GS/ES/HS/LS user data, common shader user data, and compute dispatch/program/user-data registers.
- `gc_cppdec` at base address `0xc080`: only `mmCP_DFY_CNTL` and `mmCP_DFY_STAT` appear before the chunk boundary.

The largest visible macro families by prefix are SPI, VM, GCEA, SQ, CP, and COMPUTE, reflecting that this chunk covers shader front-end, VM, cache/EA, command processor, and compute-dispatch register ranges.

## Control Flow

There is no runtime branching, function call graph, or data-flow transformation inside this chunk. The effective control flow is at compile time:

1. A C or C++ translation unit includes this header directly or through an ASIC register aggregation header.
2. The include guard prevents duplicate macro definitions within one preprocessing unit.
3. Driver code uses symbolic constants such as `mmCP_RB_RPTR` or `mmCOMPUTE_PGM_LO` in register access macros or tables.
4. Register helper code combines the offset macro with the corresponding `_BASE_IDX` macro and ASIC-specific base-address tables to form MMIO or packet register addresses.

Ordering still matters for maintainability and generated-diff review. The file is grouped by decoder address block and mostly follows increasing register offsets within each block, with intentional gaps and aliases where the hardware map has reserved ranges or multiple symbolic names for one offset.

## State And Invariants

The state encoded here is the GC 9.2.1 hardware register layout known to the AMDGPU driver:

- Every visible register offset macro has a same-name `_BASE_IDX` macro immediately nearby, and all visible base indices are `0`.
- Register offsets are literal hexadecimal constants, usually 16-bit-looking register indices rather than full byte addresses.
- Address block comments provide the decoder base address but are comments only; downstream code must not rely on the comments being machine-readable unless a generator/parser explicitly does so.
- Some duplicate offsets are intentional aliases, not necessarily defects. Visible examples include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both at `0x01c0`, many SQ instruction decode aliases at `0x037f`, and SQ thread-trace word variants sharing `0x03b0` or `0x03b1`.
- The macro namespace is global after inclusion. There are no enums, structs, typed constants, or `static inline` helpers to constrain usage.
- The include guard starts in this chunk but the closing `#endif` is outside this line range.

## Dependencies

Visible dependencies are mostly implicit:

- The header depends on the Linux DRM AMDGPU register-access convention where generated `mm*` offset names and `*_BASE_IDX` values are consumed by macros such as register read/write helpers elsewhere in the driver.
- It is part of the ASIC-specific register tree under `drivers/gpu/drm/amd/include/asic_reg/gc`, so consumers must select it only for hardware matching GC 9.2.1.
- Register field names, masks, shifts, and semantic decoding are not present in this chunk; users need companion headers for bit interpretation.
- The generated constants must stay synchronized with firmware/hardware documentation and with adjacent GC 9.2.1 register headers.
- Build dependencies are limited to the C preprocessor. This chunk introduces no include directives and declares no symbols that require linking.

## Risks

- A wrong numeric offset can make the kernel read, write, reset, or poll the wrong hardware register. The risk is higher for power, reset, VM fault, cache invalidation, ring, preemption, and compute dispatch registers visible in this range.
- Alias registers are easy to "deduplicate" incorrectly. Shared offsets may encode different access contexts or documentation names, so mechanical cleanup can break driver readability or generated-code compatibility.
- The uniform `_BASE_IDX 0` pattern is an invariant for this chunk, but later chips or blocks may use different base-index handling. Consumers should not infer whole-driver behavior from this chunk alone.
- Because this is a global macro header, name collisions are possible if included with incompatible ASIC headers in the same translation unit.
- The comments carry important address-block context but are not enforced by the compiler. If a generator emits an offset under the wrong block comment, code may still compile while hardware access is wrong.
- This range ends in the middle of `gc_cppdec`; any analysis limited to this chunk underreports CP debug/DMA/queue programming registers that continue immediately afterward.

## Unresolved Cross-Chunk References

- Lines 2517-4990, in `chunk_a01d605d67df_0002`, continue the `gc_cppdec` block starting with `mmCP_DFY_ADDR_HI`, `mmCP_DFY_ADDR_LO`, and `mmCP_DFY_DATA_*`. The `gc_cppdec` API cannot be summarized completely from this chunk.
- Later chunks are needed to see whether any `_BASE_IDX` value differs from `0` elsewhere in the same file.
- Later chunks are needed for the closing include guard and the full set of address blocks after `gc_cppdec`.
- Companion register mask/shift headers are not part of this chunk, so bit-level semantics for the listed offsets remain unresolved.


### chunk_a01d605d67df_0002 lines 2517-4990

# Chunk Research: chunk_a01d605d67df_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 2517-4990

## Scope

This chunk is a middle slice of the generated GC 9.2.1 register-offset header. It is entirely C preprocessor data: `#define` constants for GPU graphics/compute register offsets and their paired `*_BASE_IDX` segment selectors. It contains no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `gc_cppdec` address block, immediately after `mmCP_DFY_STAT_BASE_IDX`, and ends inside the `gc_gfxudec` address block at `mmCP_CE_IB2_OFFSET_BASE_IDX`. Visible address-block comments show these block boundaries: continued `gc_cppdec`, then `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, `gc_gfxdec0`, and the beginning of `gc_gfxudec`.

## APIs And Data Defined

- The public surface is 1,217 register-offset macros named like `mm<REGISTER>` and 1,217 matching `mm<REGISTER>_BASE_IDX` macros.
- `mm<REGISTER>` values are register offsets, such as `mmCP_DFY_ADDR_HI 0x1022`, `mmCP_HQD_PQ_CONTROL 0x1256`, `mmDB_RENDER_CONTROL 0x0000`, and `mmCP_CE_IB2_OFFSET 0x2099`.
- `*_BASE_IDX` values select the SoC15 base segment used by register-access macros. In this chunk, earlier CP/SPI/GDS/RAS blocks use base index `0`; `gc_gfxdec0` and `gc_gfxudec` definitions use base index `1`.
- Several names intentionally alias the same offset. Examples include `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_ME0_PIPE_PRIORITY_CNTS`/`mmCP_RING_PRIORITY_CNTS`, `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, `mmCP_PIPEID`/`mmCP_RINGID`, and the `mmCP_*ATOMIC*` aliases with `mmCP_ME_*ATOMIC*`.

Major visible register families include:

- CP command processor/debug/ring registers: DFY access, EOP wait, CPC/CPG/CPF UTCL1 controls and errors, ring-buffer base/control/read/write pointers, doorbell ranges, interrupts, VMID/preempt/status, micro-engine priority/int status, firmware program-counter starts, and instruction-cache control.
- CP scheduler and HQD registers: scheduled doorbell controls, GFX MQD base/control/status, HQD active/VMID/persistent state, queue and pipe priority, dequeue request/status, EOP, context-save, PQ/RPQ/IB control, semaphore state, HQ scheduler/status/control, and HQD performance counters.
- SPI and shader/debug controls: arbitration priorities, compute debug and trap controls, wavefront debug registers, compute queue reset, compute-unit resource reservation registers, and shader processor input/format state later in `gc_gfxdec0`.
- DIDT/CAC/TCP/GDS/RAS blocks: dynamic power/throttling indexes/data, CAC and EDC controls, TCP watch/GATCL1/perf counter registers, GDS VMID/OA/GWS/context-switch counters, and RAS signature registers for several graphics sub-blocks.
- `gc_gfxdec0` graphics pipeline context registers: DB depth/stencil/render state, CB color target state for slots 0-7, PA clip/scissor/viewport/su/sc registers, VGT primitive/tessellation/streamout state, SPI shader input/output registers, SX export/downconvert controls, IA/WD controls, and scratch/context registers.
- `gc_gfxudec` user/context command-processor registers: EOP done/fence addresses and data, stream-out and primitive statistics counters, scratch registers, append/fence/preop atomic registers, CP ME/PFP DMA and coherency registers, wait/signal semaphore addresses, and IB/RB offset/preamble tracking.

## Control Flow

There is no direct runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU code and register-table macros.

The typical consuming flow is:

1. A GC 9.2.1 consumer includes this offset header together with `gc_9_2_1_sh_mask.h`.
2. Code names a register through a token-pasting or direct macro such as `mmCP_*`, `mmSPI_*`, `mmGDS_*`, `mmDB_*`, `mmCB_*`, or `mmPA_*`.
3. SoC15 register access helpers combine the offset with the selected base segment from `*_BASE_IDX`.
4. MMIO read/write/update helpers access the resulting hardware address.

Because the chunk defines only address data, it affects behavior indirectly. A wrong offset or base index can redirect later command processor, compute queue, shader, GDS, RAS, DB/CB/PA/VGT/SPI, coherency, scratch, or DMA programming to the wrong register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to address GPU hardware state. The visible register names cover command queues and ring buffers, doorbells, VMID/preemption state, micro-engine scheduling, compute queue descriptors, shader/graphics pipeline context, depth/color state, GDS allocation and counters, RAS signatures, streamout and primitive counters, scratch state, coherency controls, semaphore waits/signals, and CP DMA command state.
- Offset/base-index pairs are part of the address contract. The same numeric offset can be valid only under its intended base segment, and some aliases deliberately share an offset under the same segment.
- The header preserves generated ordering and naming conventions used by token-pasting consumers; the names are as important as the numbers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` includes this header and the matching `gc_9_2_1_sh_mask.h` for GC register access in the graphics hub code.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes this header as part of the Vega12 hardware-manager register set.
- The matching field definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`; this offset chunk does not define bit shifts or masks.
- Register access depends on AMDGPU/SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, and SoC base-address tables/macros that interpret the `*_BASE_IDX` selectors.
- Neighbor GC 9.x offset headers may have similar register names, but this file is the GC 9.2.1-specific generated register contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any edit to an offset or `*_BASE_IDX` can silently change the hardware register accessed by consumers.
- Offset and base-index macros must stay paired. This range is internally balanced, but it starts after the first two `gc_cppdec` register pairs and ends before the rest of `gc_gfxudec`.
- Duplicate offsets are not automatically errors; this chunk contains intentional compatibility aliases and alternate names for the same register location.
- The base index changes from `0` in the CP/SPI/GDS/RAS-style address blocks to `1` at `gc_gfxdec0` and remains `1` in the visible `gc_gfxudec` portion. Moving a register name across that boundary or copying a base index mechanically would be dangerous.
- Gaps in numeric offsets are expected because the generated map omits reserved or out-of-scope registers. Gap checks must not treat non-contiguous values as defects without the hardware register database.
- Token-pasting consumers require exact macro spelling, including the `mm` prefix, instance numbers, and `_BASE_IDX` suffix.
- This is not a standalone header slice. The include guard, earlier register definitions, later register definitions, and closing `#endif` live outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 2517 contain the file license, include guard, earlier GC address blocks, and the first two visible `gc_cppdec` registers (`mmCP_DFY_CNTL` and `mmCP_DFY_STAT`) for the block continued here.
- Lines after 4990 contain the remainder of `gc_gfxudec`, including more CE command-buffer, indirect-buffer, dequeue, interrupt, GDS, DMA, preemption, performance, and command-processor registers.
- Field-level semantics for every register require `gc_9_2_1_sh_mask.h` and the hardware register specification; this chunk only provides offsets and base indexes.
- Absolute MMIO addresses require the SoC15 base-address data used by the access macros. The address-block comments list base addresses, but the code path that combines them with `*_BASE_IDX` is outside this chunk.
- The executable flows that program these registers are outside the header, primarily in AMDGPU graphics, powerplay, command processor, queue, VM, and register access code.


### chunk_f55eceea5981_0003 lines 4991-7473

# Chunk Research: chunk_f55eceea5981_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 4991-7473

## Scope And Role

This chunk is a middle slice of the generated AMD GC 9.2.1 register-offset header. It contains C preprocessor register constants only: no functions, structs, enums, executable statements, or mutable storage. The visible API is made of `#define` symbols for graphics-core MMIO offsets (`mm*`) plus their `*_BASE_IDX` selectors, followed by indexed-register offsets (`ix*`) for CAC, shader debug, and DIDT blocks.

The requested range starts inside an address block that began before the chunk (`gc_gfxudec`, base address `0x30000`) and ends inside `didtind`. Within the range, 2,423 `#define` lines are visible: 1,043 `mm*` offset macros, 1,043 matching `*_BASE_IDX` macros, and 337 `ix*` indexed-register macros. The first visible symbol is `mmCP_CE_COUNTER 0x209a`; the last visible symbol is `ixDIDT_TCP_MPD_SCALE_FACTOR 0x006c`.

## APIs And Data Defined

The direct API surface is symbolic register-address data:

- `mm<REGISTER>` macros define word offsets in SOC15 GC MMIO address spaces.
- `mm<REGISTER>_BASE_IDX` macros define the base-segment index used by SOC15 register-address helpers. In this chunk the visible `mm*` registers all use base index `1`.
- `ix<REGISTER>` macros define offsets for indexed register windows. These do not have adjacent `*_BASE_IDX` macros in this header slice because the indexed access path is selected by the caller's register-space type, such as GC CAC or DIDT indexed access.

Visible address blocks and ranges:

- Continuation of `gc_gfxudec` from line 4991 through line 5334: CP command processor, draw/dispatch indirect state, ME coherency, early RLC counters, GRBM indexing, VGT/IA/WD geometry setup, PA raster/scissor/viewport controls, SPI/SQ shader controls, SX/DB/CB render backend state, texture/cache blocks, GDS, and related graphics pipeline state.
- `gc_perfddec` at lines 5335-5728, base address `0x34000`: low/high performance counter result registers for CPG, CPF, CPC, SQ, SPI, TA, TD, TCP, TCC, TCA, DB, CB, SX, PA, VGT, IA, WD, ATC, VM, RMI, and similar graphics subblocks.
- `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` at lines 5729-5744: ATC L2 and VM L2 performance counter result registers.
- `gc_perfsdec` at lines 5745-6114, base address `0x36000`: performance-counter select, control, reset, status, and mask registers corresponding to the result counters above.
- `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_vml2pldec` at lines 6115-6146: UTCL2/ATCL2 and VM L2 performance counter configuration, control, and result-control registers.
- `gc_rlcpdec` at lines 6147-6534, base address `0x3b000`: RLC control, status, save/restore, SRAM/GPM/GPR, CP scheduler, safe-mode, power-management, and SMU handshake registers.
- `gc_pwrdec` and `gc_ea_pwrdec` at lines 6535-6834, base address `0x3c000`: clock-gating, clock-throttling, CGTS/CGTT, CGLS, and graphics clock-control registers.
- `gc_utcl2_vmsharedhvdec` at lines 6835-6964, base address `0x3ea00`: VM, XGMI, GPA/APT, active function ID, and GPU IOV virtualization registers.
- `gc_hypdec` at lines 6965-7122, base address `0x3e000`: hypervisor-visible CP/RLC microcode, fence, interrupt, doorbell, and semaphore registers.
- `gccacind` at lines 7123-7333: indexed chip-activity/counter and power-weight registers for many graphics units, plus PCC stall/throttle pattern registers.
- `secacind` at lines 7334-7340: SE CAC indexed override/control registers.
- `sqind` at lines 7341-7386: SQ wave debug indexed registers, wave TTMP/M0/EXEC state, PC/instruction snapshots, and interrupt-word aliases.
- `didtind` starts at line 7387 and continues beyond this chunk: visible DIDT controls for SQ, DB, TD, and the beginning of TCP dynamic power/throttle configuration.

## Control Flow

There is no runtime control flow inside this chunk. The macros affect control flow indirectly when included by GC, amdgpu, and powerplay code:

1. A consumer includes `gc_9_2_1_offset.h` and the matching `gc_9_2_1_sh_mask.h`.
2. SOC15 MMIO helpers such as `RREG32_SOC15()` or `WREG32_SOC15()` receive an `mm*` register macro and use token-pasted `*_BASE_IDX` data to construct the absolute MMIO address for the GC instance.
3. Indexed-register users pass `ix*` offsets through an indirect register-space selector, for example GC CAC or DIDT indexed access in power-management tables.
4. Hardware read/write side effects occur in the consumer, not in this header.

Examples of visible integration in this repository include `gfxhub_v1_1.c`, which includes this header and reads VM/XGMI GC registers through `RREG32_SOC15(GC, 0, ...)`, and `smu7_powertune.c`, which uses `ixGC_CAC_CNTL` and many `ixDIDT_*` symbols in power-tuning register tables.

## State And Data Effects

The chunk itself has no mutable state. It is compile-time address metadata for hardware state owned by the GPU.

Consumer-visible hardware state covered by this chunk includes:

- CP command buffer, indirect buffer, draw/dispatch, index, GDS backup, and coherency state.
- Graphics pipeline state across VGT, IA, WD, PA, SPI, SQ, SX, DB, CB, TA/TD/TCP/TCC/TCA, and GDS blocks.
- Performance-monitor counter values, selectors, masks, resets, and global counter controls.
- RLC firmware/control state, CP scheduling, save/restore SRAM/GPM/GPR access, safe mode, and SMU handshakes.
- Clock-gating and power-management controls in CGTS/CGTT/CGLS/CGCG families.
- VM/XGMI, GPU IOV, hypervisor CP/RLC, fence, interrupt, doorbell, and semaphore state.
- Indexed CAC and DIDT power-throttle tuning state, plus indexed SQ wave debug state.

The `*_BASE_IDX` values are part of address calculation. An offset value alone is not enough to resolve an absolute register address; the consumer also needs the correct GC base segment for index `1` or the correct indexed register aperture.

## Dependencies

- Direct include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`; it supplies masks and shifts for many registers named here.
- SOC15 register access infrastructure, including `soc15_common.h` and `RREG32_SOC15()`/`WREG32_SOC15()` style helpers, is required to turn `mm*` plus `*_BASE_IDX` into real MMIO accesses.
- Indexed register users depend on separate access-space selectors, visible in powerplay tables as values such as `GPU_CONFIGREG_GC_CAC_IND` and `GPU_CONFIGREG_DIDT_IND`.
- ASIC-specific correctness depends on the generated GC 9.2.1 register database. Similar-looking headers for other GC versions have overlapping names but different offsets and must not be substituted without checking the ASIC contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A wrong offset or base index can silently send a driver read/write to the wrong hardware register.
- `mm*` offset macros and their `*_BASE_IDX` partners must remain paired. The visible `mm*` section in this chunk is internally paired, but the first address block begins before the requested range.
- Macro names are part of the API. Many consumers use token-pasting conventions or table initializers, so renaming a macro can break compilation even when its value is unchanged.
- Duplicated numeric offsets can be intentional. For example, indexed SQ interrupt-word aliases share offset `0x20c0`; duplicate-value checks need hardware context.
- `ix*` macros use a different access path than `mm*` macros. Treating an indexed offset as an MMIO offset, or using the wrong indexed register aperture, would target the wrong state.
- Several blocks have repeated counter/control shapes. Bulk edits or regeneration diffs need to preserve the distinction between result counters, selector/control registers, indexed CAC registers, and DIDT throttle controls.
- Power and thermal tuning risk is high for `gccacind` and `didtind`: incorrect offsets can affect clock/power throttling behavior rather than merely reporting diagnostics.
- VM and hypervisor registers in `gc_utcl2_vmsharedhvdec` and `gc_hypdec` are security- and isolation-sensitive. Misaddressing these could corrupt virtualization, XGMI, interrupt, doorbell, or fence state.

## Unresolved Cross-Chunk References

- Lines before 4991 contain the start of `gc_gfxudec` and earlier CP register definitions such as the visible predecessor `mmCP_CE_IB2_OFFSET`; this chunk cannot describe that block from its beginning.
- Lines after 7473 contain the rest of `didtind`, beginning with `ixDIDT_TCP_THROTTLE_CNTL0` at line 7474, plus additional TCP/DIDT event and later indexed registers.
- Field-level semantics are outside this offset header and require `gc_9_2_1_sh_mask.h`.
- Absolute MMIO addresses require SOC15 base-address tables and helper macro definitions not present in this chunk.
- Whole-file syntactic completeness, include-guard closure, and any later address blocks are outside the requested range.


### chunk_3a699fb9e7b9_0004 lines 7474-7503

# Chunk Research: chunk_3a699fb9e7b9_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 7474-7503

## Scope

This chunk is the final DIDT indirect-register offset block for the GFX 9.2.1 graphics core register header. It defines preprocessor constants for TCP throttling, TCP EDC programming, DIDT stall event counters, late `*_CTRL1` registers for SQ/DB/TD/TCP blocks, and then closes the include guard with `#endif`.

The source file is generated-style register metadata: it exposes numeric register offsets, not executable code. The chunk depends on earlier file context for the `_gc_9_2_1_OFFSET_HEADER` include guard and for the preceding DIDT register sequence beginning before line 7474.

## APIs And Exposed Symbols

The chunk contributes these public C preprocessor APIs:

- TCP throttle and weighting offsets: `ixDIDT_TCP_THROTTLE_CNTL0` at `0x006d`, `ixDIDT_TCP_THROTTLE_CNTL1` at `0x006e`, `ixDIDT_TCP_THROTTLE_CNTL_STATUS` at `0x006f`, `ixDIDT_TCP_WEIGHT0_3` at `0x0070`, `ixDIDT_TCP_WEIGHT4_7` at `0x0071`, and `ixDIDT_TCP_WEIGHT8_11` at `0x0072`.
- TCP EDC offsets: `ixDIDT_TCP_EDC_CTRL` at `0x0073`, `ixDIDT_TCP_THROTTLE_CTRL` at `0x0074`, `ixDIDT_TCP_EDC_STALL_PATTERN_1_2` through `ixDIDT_TCP_EDC_STALL_PATTERN_7` at `0x0075`-`0x0078`, and `ixDIDT_TCP_EDC_STALL_DELAY_1`/`_2` at `0x007a`/`0x007b`.
- Stall event counter offsets: `ixDIDT_SQ_STALL_EVENT_COUNTER` through `ixDIDT_DBR_STALL_EVENT_COUNTER` at `0x00a0`-`0x00a4`.
- Final block control and threshold offsets: `ixDIDT_SQ_CTRL1`, `ixDIDT_SQ_EDC_THRESHOLD`, `ixDIDT_DB_CTRL1`, `ixDIDT_DB_EDC_THRESHOLD`, `ixDIDT_TD_CTRL1`, `ixDIDT_TD_EDC_THRESHOLD`, `ixDIDT_TCP_CTRL1`, and `ixDIDT_TCP_EDC_THRESHOLD` at `0x00b0`-`0x00b7`.

There are no functions, types, structs, enums, or inline helpers in this chunk. Consumers use these names as compile-time constants for indirect DIDT register access.

## Control Flow

There is no runtime control flow. The only preprocessing flow is the file-level include guard, opened near the top of the file as `_gc_9_2_1_OFFSET_HEADER` and closed by the `#endif` on line 7503. The macro definitions become visible only when the guard has not already been defined by a prior include.

The register sequence itself is ordered by DIDT indirect-register offset. The lines continue a TCP DIDT register run from the previous chunk and then jump from `0x007b` to the stall-event counter range at `0x00a0`, then to the control/threshold range at `0x00b0`.

## State And Data Model

The state represented here is hardware address metadata:

- `ix*` names denote indirect register indices rather than memory-mapped `mm*` register offsets with base-index companions.
- The symbols are untyped integer macro constants. They carry no register field layout, access size, volatility, or read/write policy by themselves.
- The DIDT blocks referenced by names are SQ, DB, TD, TCP, and DBR. Within this chunk, TCP has the densest coverage: throttle controls, weighting registers, EDC control, EDC stall patterns, and stall delays.
- Field-level state such as `EDC_EN`, `MIN_POWER`, `MAX_POWER`, threshold masks, and stall-pattern masks must come from matching `gc_9_2_1_sh_mask.h` definitions or compatible generated mask headers.

## Dependencies

Direct dependencies visible in the chunk:

- C preprocessor macro semantics.
- The include guard opened earlier in the same file.
- AMD GPU DIDT register naming conventions used across generated ASIC register headers.

External consumers are expected to pair these offsets with register-access helpers and indirect register spaces. Repo-wide references show analogous DIDT macros being consumed by power-management code through indirect-register programming paths such as `cgs_read_ind_register`, `cgs_write_ind_register`, `REG_SET_FIELD`, and table-driven PowerTune entries. This chunk only supplies offsets; those consumers provide the device object, DIDT indirect-register selector, read/write sequencing, and field masks.

## Risks And Invariants

- Offset correctness is critical. A single incorrect value silently redirects power/throttle programming or counter reads to the wrong DIDT register.
- The gap between `0x0078` and `0x007a` is intentional in the visible sequence; adding a guessed `0x0079` symbol would risk inventing hardware metadata not present in this generated header.
- `ixDIDT_TCP_EDC_THRESHOLD` is `0x00b7` here, while older/non-GC headers can define a similarly named TCP EDC threshold at a different offset. Cross-generation code must include the correct ASIC-specific header.
- `ixDIDT_TCP_THROTTLE_CTRL` uses offset `0x0074`; in some older DIDT layouts a nearby TCP EDC threshold symbol may occupy `0x0074`. That makes include selection and symbol provenance important when comparing SMU7/GFX7/GFX8-era code to GFX9.2.1.
- Because these are macros, duplicate definitions from another included ASIC header would become preprocessor conflicts or, worse, accidental value reuse if include ordering hides the mismatch.
- The closing `#endif` terminates the entire file. Any later generated offsets would need to be inserted before this line.

## Unresolved Cross-Chunk References

- The preceding chunk defines the start of the TCP DIDT block, including `ixDIDT_TCP_CTRL0`, `ixDIDT_TCP_CTRL2`, stall controls, stall patterns, and `ixDIDT_TCP_MPD_SCALE_FACTOR`; those names provide the sequence context for lines 7474-7487.
- Earlier chunks define the corresponding SQ, DB, TD, and DBR DIDT control/throttle/EDC offsets. This chunk references those hardware blocks only through event counters and final `CTRL1`/threshold registers.
- The matching shift/mask definitions are outside this offset header, likely in the same ASIC family's `*_sh_mask.h` file. This chunk alone cannot identify valid bitfields for any listed register.
- Runtime users and table initializers are outside this file. The exact call sites that program GFX 9.2.1 DIDT TCP throttling/EDC state must be resolved in driver power-management chunks.

