# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_56c5f36dbf47_0001: lines 1-2944
- chunk_8936cc49b2f0_0002: lines 2945-5871
- chunk_e7f622a88700_0003: lines 5872-6028

## Synthesized Findings

### chunk_56c5f36dbf47_0001 lines 1-2944

# Chunk Research: chunk_56c5f36dbf47_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`  
Line range: 1-2944

## Scope and Purpose

This chunk is the first 2944 lines of the generated AMDGPU GC 10.1.0 default-register header. It provides preprocessor constants whose names follow the register macro convention `mm<REGISTER>_DEFAULT` and whose values are the default 32-bit reset/init values for Navi10-era graphics core registers.

There are no C functions, structs, enums, variables, or executable statements in this range. The file begins with AMD's permissive license and the `_gc_10_1_0_DEFAULT_HEADER` include guard, then lists default values grouped by generated `// addressBlock:` comments. The requested range ends inside the `gc_gfxdec0` block after viewport/scissor default macros; the full block and include guard continue in later lines.

## APIs

The public surface is entirely macro-based. Each macro expands to a literal hexadecimal integer suitable for use as a reset/default value when driver code initializes or masks a corresponding hardware register.

Visible address blocks and macro counts in this chunk:

- `gc_sdma0_sdma0dec`, lines 25-522: SDMA0 defaults for power, clocks, status, UTCL1, EDC, performance counters, interrupt/IOV logs, and GFX/PAGE/RLC0-RLC7 ring, IB, doorbell, preemption, AQL, and mid-command registers.
- `gc_sdma1_sdma1dec`, lines 523-1016: SDMA1 defaults mirroring SDMA0's public queue families and engine control state, with SDMA1-specific status/default identifiers.
- `gc_grbmdec`, lines 1017-1062: GRBM control/status, soft reset, clocks, traps, scratch registers, read/write/IOV errors, fence ranges, and UTCL2 invalidation range defaults.
- `gc_cpdec`, lines 1063-1137: command processor status, busy/stall counters, ME/MEC controls, ring read/write pointer defaults, queue thresholds, ROQ/STQ/MEQ availability, and header/instruction pointer dumps.
- `gc_padec`, lines 1138-1214: primitive assembly, geometry, VGT, WD/IA UTCL1, PA/SC binner, shader-array config, cache invalidation, and raster/frontend FIFO defaults.
- `gc_sqdec`, lines 1215-1291: shader queue/SQC/LDS config, thread trace, watchpoints, UTCL0 controls, interrupt masks, timing, EDC, and indirect-index defaults.
- `gc_shsdec`, lines 1292-1368: shader processor interface and SX defaults, including wave limits, lifetime controls/statuses, export/scoreboard buffer sizing, WGP masks, GDS credits, and trap-screen base/mask registers.
- `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, and small memory/client blocks, lines 1369-1611: texture/TA/TD controls, GDS controls/faults/EDC, DB/CB/GB backend and tile/macro-tile defaults, GCEA, RMI, PMM, UTCL1, and GC ATC L2 defaults.
- `gc_gcvml2pfdec`, `gc_gcvml2vcdec`, `gc_gcvmsharedpfdec`, and `gc_gcvmsharedvcdec`, lines 1612-1889: GCVM L2 protection-fault, VM context, invalidate-engine semaphore/request/ack/address-range, page-table base/start/end, shared virtualization, aperture, FB/AGP, and MX L1 TLB defaults.
- `gc_gceadec`, `gc_tcdec`, `gc_shdec`, `gc_cppdec`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, and the beginning of `gc_gfxdec0`, lines 1890-2944: GCEA DRAM/IO arbitration and address decoding, TCP/TCI defaults, graphics and compute shader program/user-data defaults, CP/CPC/CPC HQD queue-management defaults, dynamic power/thermal stubs, cache/TCP/GDS processor defaults, and early DB/PA/CB viewport/scissor/render-state defaults.

The macros do not encode register addresses or bit masks. Those are supplied by paired generated headers such as `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time flow is limited to the include guard:

- `#ifndef _gc_10_1_0_DEFAULT_HEADER`
- `#define _gc_10_1_0_DEFAULT_HEADER`

The closing `#endif` is outside the requested range because the full header continues through line 6028. Consumers decide when and whether to write these defaults to hardware registers; this header only provides constants.

## State and Data Model

The data model is a flat compile-time table of register reset values partitioned by GC hardware address block. The values represent hardware-facing state rather than software-owned state. Important state families visible here include:

- SDMA engine defaults for two engines and multiple queues per engine: base/rptr/wptr registers, doorbell offsets, IB controls, AQL controls, context status, preemption controls, CSA addresses, watermark registers, and mid-command recovery dwords.
- Graphics hub and VM defaults: invalidate engine sem/request/ack registers, address ranges, VM context page table base/start/end pairs, fault status/address registers, cache/TLB controls, protection-fault defaults, and shared aperture/location state.
- Graphics pipeline defaults: GRBM, CP, PA/VGT/WD/GE, SQ/SQC/SPI/SX, TCP/TCI, DB/CB/GB, GDS, and early `gc_gfxdec0` render/scissor/viewport state.
- Memory, fabric, and arbitration defaults: GCEA DRAM and IO client-to-group maps, priorities, queueing, urgency, address decoding, channel/bank configuration, request controls, credits, and cache-control defaults.
- Queue and scheduler defaults: CP/CPC/MEC controls, HQD queue registers, IB/ring pointer defaults, queue thresholds, preemption, EOP/interrupt state, and doorbell-related registers.

Most defaults are `0x00000000`, but non-zero values capture important reset policy, such as SDMA power/control defaults, SDMA ring control values, queue/context status seeds, GB address configuration, shader masks, wave ID limits, cache/UTCL controls, arbitration maps, macro-tile modes, and viewport/scissor mask defaults.

## Dependencies

This header has no `#include` directives and depends only on the C preprocessor. It is not useful alone for register programming because it lacks register offsets, field masks, and register access helpers.

Visible repository dependency context:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c` includes `gc/gc_10_1_0_default.h` together with `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.
- The matching offset and sh/mask headers in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/` define the register addresses and fields that correspond to these default macros.
- Adjacent generation headers such as `gc_9_0_default.h` and `gc_10_3_0_default.h` provide similar generated default-value tables for related ASIC generations; consumers must use the generation-matched set.

Driver code typically combines these constants with AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, and generation-specific register offset macros. This chunk itself does not reference those helpers.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants are generated hardware defaults; changing a value or associating it with the wrong ASIC generation can silently alter low-level GPU initialization, power behavior, VM invalidation, ring setup, cache policy, or graphics pipeline reset state.

The macro names are globally visible preprocessor symbols. Including multiple default headers for different GC generations in the same translation unit could create collisions for common names such as `mmCP_MEC_CNTL_DEFAULT` or `mmDB_RENDER_CONTROL_DEFAULT`.

Defaults are raw integers with no type, width validation, address binding, or semantic checking. A caller can use a default for the wrong register, apply it with the wrong mask, or use it on unsupported hardware without a compile-time error.

Many blocks contain repeated per-engine, per-queue, per-context, or per-viewport patterns. Repetition makes off-by-one and copy/paste mistakes easy in downstream code, especially for SDMA0 versus SDMA1, VM invalidate engine numbers, VM context numbers, shader stages, and GFX/RLC queue variants.

Several non-zero defaults encode policy-sensitive state: power gating and clock controls, VM/TLB invalidation controls, SDMA context/ring controls, cache controls, shader resource defaults, arbitration priorities, and memory address decoding. Treating these as arbitrary reset values without matching the offset and field mask headers may cause hangs, bad memory routing, stale translations, or command processor/SDMA queue failures.

## Unresolved Cross-Chunk References

- `gc_gfxdec0` starts at line 2882 and continues after line 2944. The chunk ends after `mmPA_SC_VPORT_SCISSOR_7_BR_DEFAULT`, before later viewport/scissor entries and the rest of the graphics context defaults.
- The include guard closes after the requested range; this chunk alone is not a complete standalone header.
- Later address blocks after line 2944 include additional graphics, user-config, compression, GL/cache, performance, RLC, power, hypervisor, indirect, and indexed register defaults that are not visible here.
- Any full-file inventory must merge this chunk with subsequent chunks to avoid treating `gc_gfxdec0` as complete.
- Consumer behavior is only partially visible from this header. The exact initialization order, masks applied to defaults, and ASIC-conditional use sites must be resolved in AMDGPU source files such as `gfxhub_v2_0.c` and related GC/SDMA/GFX initialization code.


### chunk_8936cc49b2f0_0002 lines 2945-5871

# Chunk Research: chunk_8936cc49b2f0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`
Line range: 2945-5871

## Scope

This chunk is a middle slice of the generated AMD GC 10.1.0 default-value header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, branches, loops, or direct MMIO operations.

The range defines 2,840 visible `#define` macros over 2,927 lines. It starts inside the `gc_gfxdec0` address block opened in the previous chunk, spans many complete GC address blocks, and ends inside the `sqind` indexed address block just before additional SQ and DIDT defaults continue in the next chunk.

## APIs And Data Defined

- The public API surface is a set of register reset/default constants named `<register>_DEFAULT`.
- `mm..._DEFAULT` macros describe memory-mapped GC register defaults.
- `ix..._DEFAULT` macros describe indexed-register defaults, mostly CAC, SPM, SQ wave, and DIDT-adjacent indexed register families in this range.
- All values are compile-time integer literals, usually 32-bit hexadecimal defaults. Most are `0x00000000`; the non-zero values encode hardware reset state, safe default selection values, default masks, clock/power-gating controls, performance-counter selectors, arbitration weights, or firmware-visible limits.
- Address-block comments are the only structural metadata. They preserve generated ordering and group the macros by hardware block.

Visible block coverage:

- Continuation of `gc_gfxdec0` from line 2945 through line 3524: viewport scissors and depth ranges, raster and screen extent controls, CP pipe/ring/VM identifiers, VGT/IA state defaults, CB/DB render state defaults, PA/CL viewport and user clip-plane defaults, SPI pixel-shader input controls, shader program resource defaults, SQ wave and shader state, GDS/GWS/OA state, and general graphics pipeline defaults.
- `gc_gfxudec`: CP user/data path defaults, end-of-pipe fence/report registers, streamout and primitive statistics counters, scratch registers, CP atomic/preop registers, CP DMA/PFP/ME controls, RB/IB offsets, indirect buffer preamble defaults, GRBM status/indexing, VGT TF ring sizing, GDS atom counters, and related command-processor visible state.
- `gc_cprs64dec`: MES command processor defaults, including MES program-counter start, MES control, pipe priorities, queue and doorbell defaults, per-pipe process quantum, and MES general-purpose register defaults.
- `gc_gusdec`: GUS arbitration, priority aging, queuing, quantization, DRAM/IO grouping, SDP credits/reserves/request control, performance counter result/status, error status, and FIFO/control defaults.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: GL1/CH/GL2 cache and channel defaults, including burst masks, burst controls, pipe steering, GL2C/GL2A address matching, writeback/invalidate default, compression-manager controls, and cache control defaults.
- `gc_perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, and `gc_gcatcl2perfddec`: performance-counter result/data register defaults, almost entirely zero.
- `gc_perfsdec`, `gc_gcvml2perfsdec`, and `gc_gcatcl2perfsdec`: performance-counter selector defaults for CP, SPI, SQ, TCP, GL2, GL1, CH, RMI, CHA, GUS, ATC L2, and VM L2 blocks. Many selector defaults are sentinel-like non-zero masks such as `0x000fffff`, `0x000003ff`, or SQ selector values `0x0000f000`.
- `gc_gcatcl2pfcntldec`, `gc_gcvml2pldec`, and related blocks: ATC L2 / VM L2 performance counter control, result, low/high result, and select defaults.
- `gc_rlcdec`, `gc_rlcrdec`, and `gc_rlcsdec`: RLC control, power management, GPM timers, load-balancing masks, clock-gating and light-sleep controls, SPM controls, interrupt disables, pace timers, scratch/stat registers, RLCS exception and auxiliary registers, soft-reset, power-brake, and UTCL2 controls.
- `gc_pwrdec`: CGTS and CGTT clock/power state defaults for shader arrays, WGP/CU lanes, SIMD/TATD/TCP controls, graphics clock tree controls, cache/CB/DB/RLC/GUS/PH clock controls, and GC CAC clock gating.
- `gc_hypdec`: hypervisor/SR-IOV related command processor instruction-cache base controls, MES local masks and bounds, GFX pipe priority, GRBM SR data, GC interrupt cookie pointer, RLC virtual-function timers, GPU IOV doorbell/mask/status defaults, clock controls, and interrupt disable defaults.
- `gc_sdma0_sdma0hypdec` and `gc_sdma1_sdma1hypdec`: SDMA VM context, VM hole, power status, register type masks, and hypervisor context defaults for both SDMA engines.
- `gc_gcvmsharedhvdec`: shared GCVM hypervisor defaults for VM/IOMMU flush, context override, context register storage, AGP base/top/bot, L2 protection fault status/address, physical address, PDE fault class, IOMMU control, and GCUTCL2 CGTT control.
- `gccacind` and `secacind`: GC and shader-engine CAC controls, override selectors/values, per-block CAC weight tables, stall/release/power-break LUTs, fixed pattern counters, and update status.
- `spmglbind` and `spmind`: global and per-shader-engine SPM sample-delay defaults for CP, GDS, GCR, GE, cache/channel, ATC/VM L2, SDMA, EA, shader-array, WGP, TA/TD/TCP, SQG, CBR/DBR, and other monitored blocks.
- `sqind`: first part of indexed SQ wave debug state defaults, including wave mode/status/trap status, hardware IDs, GPR/LDS allocation, PC, instruction word, IB debug/status, scheduler mode, VGPR offset, and TTMP0-TTMP11.

## Control Flow

There is no runtime control flow in this chunk. The macros affect runtime behavior only when included by AMDGPU code and substituted into register initialization, reset, diagnostic, or field-update logic.

The typical consuming flow is:

1. GC 10.1.0 code includes `gc_10_1_0_offset.h`, `gc_10_1_0_sh_mask.h`, and this `gc_10_1_0_default.h` header.
2. Offset macros identify register addresses; shift/mask macros identify bit fields; this header supplies reset/default values for those registers.
3. Consumer code may compare live hardware state against defaults, initialize a register from a default macro, or use a default as a base value before setting specific fields.
4. MMIO access is performed by AMDGPU helper macros and functions outside this header.

The only direct include found in this repository slice is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c`, which includes the GC 10.1.0 offset, shift/mask, and default headers together.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants model hardware reset/default state for GC pipeline, command processor, MES, cache, performance, RLC, power, hypervisor, SDMA, VM, CAC, SPM, and SQ wave debug registers.
- Non-zero defaults are the most semantically important state in this range. Examples include:
  - Graphics frontend defaults such as `mmPA_SC_MODE_CNTL_1_DEFAULT` = `0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT` = `0x000000ff`, `mmGRBM_GFX_INDEX_DEFAULT` = `0xe0000000`, screen extent min/max defaults, and GDS atom completion.
  - CP/MES defaults such as `mmCP_COHER_START_DELAY_DEFAULT` = `0x00000020`, `mmCP_DMA_CNTL_DEFAULT` = `0x00100020`, MES pipe priorities, per-pipe quantums, and selected MES GP defaults.
  - GUS, GL1, CH, and GL2 defaults for arbitration, burst control, pipe steering, address matching, compression/cache controls, and error/status reset values.
  - Performance selector sentinels and result-control values across CP, SPI, SQ, TCP, GL2, GL1, CH, RMI, CHA, GUS, ATC L2, and VM L2.
  - RLC defaults for control enable, GPM timer intervals, load-balancing masks, CGCG/CGLS ramp controls, dynamic power-gating status/request, interrupt disables, and pace timers.
  - Power/clock defaults for CGTS and CGTT registers, including repeated per-SA/per-WGP/per-CU values and many `0x00000100` clock-control defaults.
  - Hypervisor and SR-IOV defaults such as MES masks/bounds, RLC virtual-function timer intervals, GPU IOV masks/status, and interrupt-disable masks.
  - CAC weights and control defaults, especially `ixGC_CAC_CNTL_DEFAULT` and `ixSE_CAC_CNTL_DEFAULT` = `0x000001fe`, plus many per-block `0x00010001` weight values.
- If consumer code writes these defaults to hardware, the affected state spans command submission, graphics pipeline setup, cache/cache-coherency behavior, performance monitoring, RLC-managed power behavior, virtualization-visible registers, SDMA VM handling, VM/IOMMU fault tracking, CAC accounting, and SPM sampling.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` supplies the matching register offsets. This chunk names defaults but not addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h` supplies field shifts and masks for the same register generation. This chunk does not describe bit layout.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c` directly includes this header with the matching offset and shift/mask headers.
- SOC15/AMDGPU register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD` are outside this chunk. They are the runtime machinery that makes these generated constants useful.
- Hardware semantics for each literal come from AMD's GC 10.1.0 register specification and the generator that produced this file; the chunk has no explanatory comments beyond address-block labels.

## Risks And Invariants

- Numeric fidelity is the central invariant. A default-value typo can compile cleanly and still change hardware initialization, reset assumptions, or diagnostics.
- Macro names are API. Token-pasting and direct references depend on exact generated spellings such as `mm..._DEFAULT` and `ix..._DEFAULT`.
- This chunk is not a standalone header. It relies on the include guard and earlier address-block context from previous lines, and the closing `#endif` is after later chunks.
- Chunk-local address-block boundaries are incomplete: line 2945 is already inside `gc_gfxdec0`, and line 5871 ends before the `sqind` block completes.
- Most values are zero, so the small set of non-zero defaults are easy to overlook during review. They carry most of the behavioral meaning in this slice.
- Several defaults are all-ones masks, large masks, or sentinel selector values, for example `0xffffffff`, `0x7fffffff`, `0x000fffff`, and `0x000003ff`. Treating them as ordinary counter reset values may be wrong; many are disables, masks, invalid selectors, or full-width default bitmaps.
- `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT` is visibly defined as `0x10000ffff`, wider than 32 bits as written. This may be intentional generated data for a wider register representation, but any consumer that truncates defaults to 32-bit storage would lose the high bit.
- Repeated generated patterns are intentional and topology-sensitive. The CGTS WGP/CU defaults repeat across SA0/SA1 and WGP indices; deleting apparent duplication would remove real per-instance register defaults.
- Indexed `ix...` defaults have different access paths from `mm...` MMIO defaults. Consumers must not assume `ix` names can be used with ordinary MMIO register offsets without the relevant indexed-register access protocol.
- Performance counter defaults include selector sentinels and result controls; applying them during active profiling could disable, redirect, or invalidate measurements.
- RLC, CGTT, CGTS, CAC, and IOV defaults are power-management and virtualization sensitive. Incorrect defaults in these families can cause hangs, misreported VF state, broken clock gating, or invalid power-accounting behavior.

## Unresolved Cross-Chunk References

- Lines 1-2944 contain the file prologue, include guard, early SDMA defaults, and the beginning of `gc_gfxdec0`; this chunk starts mid-block at viewport scissor defaults.
- Lines 5872 onward continue `sqind` with TTMP12-TTMP15, M0, EXEC, flat scratch, XNACK mask, SQ interrupt words, and later DIDT defaults. The SQ wave debug block must be merged with the next chunk for a complete picture.
- The generated header's final `#endif` is outside this chunk.
- Register addresses and field layouts are unresolved here and require the matching `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h` files.
- Runtime use sites beyond the direct `gfxhub_v2_0.c` include require whole-tree consumer analysis; this chunk only proves the constants exported by the header.


### chunk_e7f622a88700_0003 lines 5872-6028

# Chunk Research: chunk_e7f622a88700_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`
Line range: 5872-6028

## Scope

This chunk is the tail of the generated GC 10.1.0 register-default header. It contains only C preprocessor constants and the closing `#endif` for the file guard `_gc_10_1_0_DEFAULT_HEADER`. There are no functions, structs, inline helpers, or executable statements in this range.

The chunk covers two adjacent register-default groups:

- Final SQ wave/debug defaults for `ixSQ_WAVE_TTMP12_DEFAULT` through `ixSQ_INTERRUPT_WORD_WAVE_DEFAULT`.
- The `didtind` address block defaults for DIDT controls, stall patterns, EDC controls, delays, status/counter registers, and stall-event counters across SQ, DB, TD, and TCP sub-blocks.

## APIs And Exports

The public API surface is a set of macros named `*_DEFAULT`. Consumers include this header to obtain ASIC-specific reset/default values for GC 10.1.0 registers. The matching register addresses and bitfield masks are defined outside this chunk in companion headers such as `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.

Visible SQ wave/interrupt defaults:

- `ixSQ_WAVE_TTMP12_DEFAULT` through `ixSQ_WAVE_TTMP15_DEFAULT`
- `ixSQ_WAVE_M0_DEFAULT`
- `ixSQ_WAVE_EXEC_LO_DEFAULT` and `ixSQ_WAVE_EXEC_HI_DEFAULT`
- `ixSQ_WAVE_FLAT_SCRATCH_LO_DEFAULT`, `ixSQ_WAVE_FLAT_SCRATCH_HI_DEFAULT`, and `ixSQ_WAVE_FLAT_XNACK_MASK_DEFAULT`
- `ixSQ_INTERRUPT_WORD_AUTO_DEFAULT`, `ixSQ_INTERRUPT_WORD_ERROR_DEFAULT`, and `ixSQ_INTERRUPT_WORD_WAVE_DEFAULT`

Visible DIDT defaults are grouped by hardware client:

- `ixDIDT_SQ_*_DEFAULT` for shader queue DIDT control, stall, EDC, delay, status, overflow, rolling power delta, performance counter, and stall event counter registers.
- `ixDIDT_DB_*_DEFAULT` for depth block DIDT registers with a similar shape, but this chunk exposes only `EDC_STALL_DELAY_1` for DB.
- `ixDIDT_TD_*_DEFAULT` for texture data DIDT registers, including three EDC stall delay defaults.
- `ixDIDT_TCP_*_DEFAULT` for texture cache processor DIDT registers, including a wider `CTRL_OCP` default than SQ/DB/TD.

## Control Flow

There is no runtime control flow. Inclusion control is limited to the header guard opened earlier in the file and closed by the final `#endif` at line 6028. All values are resolved by the C preprocessor at compile time.

The only ordering signal inside the chunk is organizational:

1. It finishes an SQ wave-state/default area that began in an earlier chunk.
2. It starts the `// addressBlock: didtind` block at line 5887.
3. It lists DIDT default values in repeated SQ, DB, TD, TCP order.
4. It ends with four DIDT stall event counter defaults and the file guard terminator.

## State And Data Semantics

The macros represent immutable compile-time reset/default register data. Most state defaults are zero, especially status, overflow, performance counter, throttle, weight, release counter, delay, and wave-state registers.

Notable nonzero defaults in the DIDT groups:

- `CTRL0_DEFAULT = 0x0000ff00` for SQ, DB, TD, and TCP. Based on matching masks in `gc_10_1_0_sh_mask.h`, this populates the high-power threshold field while leaving visible enable/control bits cleared.
- `CTRL1_DEFAULT = 0x00ff00ff` and `CTRL2_DEFAULT = 0x18800004` for all four DIDT clients.
- `CTRL_OCP_DEFAULT = 0x000000ff` for SQ, DB, and TD, while TCP uses `0x0000ffff`. This is a client-specific difference and should not be normalized without hardware documentation.
- `STALL_CTRL_DEFAULT = 0x00fff000`, `TUNING_CTRL_DEFAULT = 0x00010004`, `STALL_AUTO_RELEASE_CTRL_DEFAULT = 0x00ffffff`, and `CTRL3_DEFAULT = 0x00038000` for all four clients.
- Stall pattern defaults repeat across all clients: `0x01010001`, `0x11110421`, `0x25291249`, and `0x00002aaa`.
- EDC defaults mirror the normal stall-pattern defaults, with `EDC_CTRL_DEFAULT = 0x00001c00` and `EDC_TIMER_PERIOD_DEFAULT = 0x00003fff`.

The trailing event counter defaults for SQ, DB, TD, and TCP are all zero, indicating counters begin cleared at the default level.

## Dependencies

This chunk depends on context from the rest of `gc_10_1_0_default.h`:

- The header guard and copyright/license text are outside this line range.
- Earlier chunks define preceding GC 10.1.0 default macros and the beginning of the SQ wave register group.
- The final `#endif` here closes a guard opened near the start of the file.

The macros are intended to be paired with generated companion files:

- `gc_10_1_0_offset.h` provides matching register address macros such as `ixSQ_WAVE_TTMP12`, `ixSQ_INTERRUPT_WORD_AUTO`, `ixDIDT_SQ_CTRL0`, `ixDIDT_TCP_CTRL_OCP`, and `ixDIDT_TCP_STALL_EVENT_COUNTER`.
- `gc_10_1_0_sh_mask.h` provides bitfield shifts and masks for registers in this chunk, such as `SQ_INTERRUPT_WORD_AUTO__*` and `DIDT_SQ_CTRL0__*`.

Within the inspected tree, `amdgpu/gfxhub_v2_0.c` includes `gc/gc_10_1_0_default.h` together with the matching offset and mask headers. Other GC 10.1.0 users include the offset and mask headers without necessarily including this default header.

## Risks

The main risk is hardware configuration drift. These constants are generated or vendor-sourced register defaults, and incorrect manual edits can change GPU initialization, diagnostics, throttling, or power-management assumptions.

Specific visible risks:

- The repeated SQ/DB/TD/TCP DIDT pattern makes copy/paste mistakes easy to miss. TCP's `CTRL_OCP_DEFAULT` differs from the other clients and is a likely source of accidental over-normalization.
- DB exposes fewer EDC stall delay macros in this chunk than SQ, TD, and TCP. That may be intentional register-layout asymmetry, but any code assuming every DIDT client has delay registers 1 through 3 would need confirmation from the offset/mask headers.
- Some matching masks use long constants with high bits, for example `SQ_INTERRUPT_WORD_AUTO` masks in the companion sh/mask header. Consumers must avoid truncation assumptions when manipulating these fields.
- Because this file is a header full of macros, symbol collisions or stale generated values would surface at compile time or during low-level GPU behavior, not as local type-checkable API failures.

## Unresolved Cross-Chunk References

- The start of the SQ wave default group is outside this chunk, so a merged report should connect `TTMP12` through `TTMP15` with `TTMP0` through `TTMP11` and any earlier SQ wave defaults.
- The header guard opening, include intent, and complete file-level ordering are outside this chunk.
- No direct writer or initializer code appears here. A file-level report should inspect consumers of `gc_10_1_0_default.h`, especially whether any code actually writes the DIDT defaults during initialization or whether these values are retained only as generated reference data.
- Hardware meaning for each DIDT field is only partially inferable from the companion mask names. Full semantics require the offset/mask chunks and any AMD register documentation or initialization code that uses these macros.

