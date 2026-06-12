# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9822878480d6_0001: lines 1-2470
- chunk_ee550ac39129_0002: lines 2471-4975
- chunk_1ca95146bc26_0003: lines 4976-7442
- chunk_7ba7bdb1a76f_0004: lines 7443-9947
- chunk_3747b62c715e_0005: lines 9948-11375

## Synthesized Findings

### chunk_9822878480d6_0001 lines 1-2470

# Chunk Research: chunk_9822878480d6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`  
Line range: 1-2470

## Scope

This chunk covers the opening 2,470 lines of the generated AMD GC 10.1.0 register-offset header. It contains the license header, the start of the include guard `_gc_10_1_0_OFFSET_HEADER`, two standalone SQ debug status offset definitions, and six GC address-block sections:

| Lines | Address block | Commented base address | Register coverage in this chunk |
| --- | --- | --- | --- |
| 29-1033 | `gc_sdma0_sdma0dec` | `0x4980` | `mmSDMA0_DEC_START` through `mmSDMA0_RLC7_MIDCMD_CNTL_BASE_IDX` |
| 1036-2032 | `gc_sdma1_sdma1dec` | `0x6180` | `mmSDMA1_DEC_START` through `mmSDMA1_RLC7_MIDCMD_CNTL_BASE_IDX` |
| 2035-2122 | `gc_grbmdec` | `0x8000` | `mmGRBM_CNTL` through `mmGRBM_SCRATCH_REG7_BASE_IDX` |
| 2125-2270 | `gc_cpdec` | `0x8200` | `mmCP_CPC_STATUS` through `mmCP_ROQ_DB_STAT_BASE_IDX` |
| 2273-2422 | `gc_padec` | `0x8800` | `mmVGT_VTX_VECT_EJECT_REG` through `mmPA_SC_TILE_STEERING_CREST_OVERRIDE_BASE_IDX` |
| 2425-2470 | `gc_sqdec` | `0x8c00` | `mmSQ_CONFIG` through `mmSQ_SHADER_TBA_LO_BASE_IDX`; this address block continues after the chunk |

The chunk is declarative preprocessor data only. It defines register offset macros and companion `_BASE_IDX` macros; it has no functions, structs, enums, executable statements, or local include directives.

## APIs And Constants

- The public surface is a set of `#define` macros intended for AMDGPU register access code.
- Register offset macros use the `mm<REGISTER_NAME>` form, for example `mmSDMA0_CNTL`, `mmGRBM_STATUS`, `mmCP_CPC_STATUS`, `mmVGT_SYS_CONFIG`, and `mmSQ_CONFIG`.
- Companion base selector macros use `mm<REGISTER_NAME>_BASE_IDX`. In this chunk all emitted `_BASE_IDX` values are `0`.
- The requested range contains 2,424 `#define mm...` lines: 1,223 register-value macros and 1,201 `_BASE_IDX` macros.
- Lines 24-27 define `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL_BASE_IDX`, `mmSQ_DEBUG_STS_GLOBAL2`, and `mmSQ_DEBUG_STS_GLOBAL2_BASE_IDX` before the first address-block comment. These belong to the SQ debug/status area but are outside the later `gc_sqdec` block comment in this slice.
- `gc_sdma0_sdma0dec` and `gc_sdma1_sdma1dec` dominate the chunk. They expose two mirrored SDMA engine register maps with offsets shifted from `0x0000..0x0429` for SDMA0 to `0x0600..0x0a29` for SDMA1.
- The SDMA sections include engine control and power registers, page-gating context registers, clock/chicken bits, GB address configuration, ring-buffer read/write pointer registers, indirect-buffer registers, context status, doorbell controls, watermark and skip controls, VM/context registers, activity/idle controls, interrupt and error logs, performance counters, UTCL1 controls/status, AQL status, atomic controls, and repeated GFX/PAGE/RLC0-RLC7 queue contexts.
- The `gc_grbmdec` section exposes graphics register-bus manager controls/status: general control, power/clocking controls, per-shader-engine status, soft reset, read/write/IOV error registers, trap address/data masks, fence ranges, `GRBM_NOWHERE`, and scratch registers 0-7.
- The `gc_cpdec` section exposes command processor status and queue/ROQ observability registers: CPC/CPF status, busy and stalled stats, MEC controls/header dumps, command interrupt status/control, GDS and AQL wait status, EOP controls, HQD queue-status registers, pipe stats, CE split/ROQ stats, and ROQ threshold/database stats.
- The `gc_padec` section exposes front-end primitive assembly, geometry, work distributor, input assembler, clipping/setup, binning, shader-array config, DMA primitive/streamout, FIFO sizing, UTCL1, trap-screen locks, and PA_SC/PA_PH enhancement and performance controls.
- The partial `gc_sqdec` section starts shader core/system queue definitions: SQ/SQC/LDS configuration, wave priority, SQG status/config, FIFO sizes, DSM controls, runtime config, shader memory bases/config, shader processor config, arbiter config, shader-rate config, interrupt controls, UTCL0 controls/status, and begins shader trap base address definitions with `mmSQ_SHADER_TBA_LO`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard opened at lines 21-22:

- `#ifndef _gc_10_1_0_OFFSET_HEADER`
- `#define _gc_10_1_0_OFFSET_HEADER`

The closing `#endif` is outside this chunk because the source file continues beyond line 2470.

At use sites, these constants are expected to flow into AMDGPU register read/write helper macros or generated register tables. Typical use combines an `mm...` offset macro with its `_BASE_IDX` selector and, when field-level access is needed, matching shift/mask macros from the companion `gc_10_1_0_sh_mask.h` header.

## State And Ownership

- This chunk owns no C objects and allocates no memory.
- The meaningful state is external hardware state addressed by the macros. The header names MMIO registers for SDMA engines, GRBM, CP, PA/front-end blocks, and SQ/SQG shader-system blocks.
- `_BASE_IDX` acts as part of the register-addressing contract. Even though all visible base indices are `0`, callers should treat the index as semantically paired with the offset macro rather than deriving it from the numeric offset.
- The SDMA0 and SDMA1 blocks are separate hardware instances. Their register sets are mostly mirrored by name and purpose, but consumers must use the correct instance prefix because offsets differ.
- The repeated `GFX`, `PAGE`, and `RLC0` through `RLC7` SDMA queue register groups represent independent queue/context state, including ring base pointers, read/write pointers, IB state, doorbell state, context status, VM/context controls, and mid-command data/control registers.
- GRBM scratch registers in this range represent shared graphics-manager scratch state, not local software variables.

## Dependencies

- This header depends only on the C preprocessor and inclusion by AMDGPU source files; it has no `#include` statements in this range.
- It is part of the generated AMD ASIC register contract under `drivers/gpu/drm/amd/include/asic_reg/gc/`.
- The companion field-layout header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h` supplies bit shifts and masks for many of the register names defined here.
- Runtime users are expected elsewhere in the AMDGPU DRM driver, especially GC/SDMA/GFX/CP initialization, reset, queue management, interrupt/error handling, virtualization/IOV handling, and debugging paths that access GC 10.1.0 registers.
- Address-block comments provide hardware grouping metadata but are comments only; build-time consumers rely on the `#define` names and values.

## Risks And Edge Cases

- This is generated hardware contract data. A wrong offset or wrong `_BASE_IDX` can silently direct MMIO reads/writes to the wrong hardware register.
- The line range starts at the file beginning but ends in the middle of the `gc_sqdec` address block. Any per-block analysis of SQ/SQG registers must merge with the following chunk.
- The include guard is opened here but not closed in this chunk. Chunk-local parsers must not treat this as an unterminated standalone header defect.
- Twenty-two register-value macros in the SDMA sections have no visible `_BASE_IDX` companion in this range: `mmSDMA0_GPU_IOV_VIOLATION_LOG`, `mmSDMA0_GFX_DOORBELL_LOG`, `mmSDMA0_PAGE_DOORBELL_LOG`, `mmSDMA0_RLC0_DOORBELL_LOG` through `mmSDMA0_RLC7_DOORBELL_LOG`, and the corresponding `mmSDMA1_*` names. This appears intentional in the generated file because the paired base-index macros are absent, not merely outside the requested range.
- `gc_sdma0_sdma0dec` has 1,003 `#define mm...` lines while `gc_sdma1_sdma1dec` has 995. The SDMA engines are mostly mirrored, but tooling should not assume exact one-for-one macro counts without comparing names.
- Many register names are semantically powerful control points: reset, clock/power gating, interrupts, VM/UTCL invalidation, IOV error logs, queue doorbells, and ring pointers. Mechanical edits or generated-regeneration drift here can cause hard-to-diagnose GPU hangs or security/virtualization isolation bugs.
- The header provides offsets only. Bit-field interpretation depends on matching shift/mask definitions; using an offset without the correct ASIC-specific field layout can corrupt unrelated bits.
- Numeric offsets are not sufficient to identify a register across address blocks. Names, address-block context, and base selectors should be preserved together.

## Unresolved Cross-Chunk References

- The `gc_sqdec` block continues after line 2470. The next chunk is needed to complete SQ shader trap, shader memory, SQ/SQC/SQG debug/status, and any later GC address blocks.
- The closing include guard and the remainder of `gc_10_1_0_offset.h` are outside this chunk.
- Field-level meanings for all visible registers require `gc_10_1_0_sh_mask.h`; this chunk only gives offsets and base indices.
- Actual call sites that read/write these macros are outside the header and must be inspected separately to determine which registers are initialization-time only, runtime-polled, interrupt-related, debug-only, or virtualization-sensitive.
- The authoritative generator or register database for these macros is not visible in this chunk, so the reason for SDMA doorbell-log macros lacking `_BASE_IDX` companions remains unresolved from this slice alone.


### chunk_ee550ac39129_0002 lines 2471-4975

# Chunk Research: chunk_ee550ac39129_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`  
Line range: 2471-4975

## Scope Notes

This chunk is a generated AMD GPU register-offset header segment for the GC 10.1.0 register map. It contains C preprocessor constants only: each visible register name is exposed as an `mm...` macro with a hexadecimal register offset, usually followed by a companion `..._BASE_IDX` macro whose value is `0`. There are no functions, types, runtime branches, or executable statements in this range.

The range starts inside the `gc_sqdec` address block that began before this chunk and ends inside the `gc_cppdec` address block. Within the requested lines there are 1,215 register-offset macros and 1,214 complete `BASE_IDX` companion macros; the mismatch is because line 4975 contains `mmCPC_DDID_BASE_ADDR_LO` and its companion appears immediately after this chunk.

## APIs and Responsibilities

The public API surface of this chunk is the set of preprocessor names consumed by AMDGPU driver code to address hardware registers. The macros are part of the include-layer contract used by register access helpers, packet-building code, initialization tables, debug paths, and power/error-management code elsewhere in the driver.

Major visible register families include:

- `SQ`/`SQC`/`SQG`: shader queue and shader cache constants, including shader trap/TMA/TBA high/low pieces, watchpoint registers, thread-trace buffer/status/counters, indirect SQ access, time registers, loop-buffer counters, EDC controls, and SQC UTCL0 cache controls.
- `SPI`/`SX`: shader processor interpolator and shader export/control registers, including wave limits, wave lifetime limits/status arrays, LDS/shared settings, shader program resources, shader user data windows, request controls, and priority/user accumulators for graphics shader stages.
- `TD`, `TA`, `TCP`, `TCI`: texture/data/cache-related register constants such as power/control, status, invalidation, EDC, and scratch registers.
- `GDS`: global data share configuration, VMID/partition sizing, address/watch controls, OAC controls, and work-distributor CSB register constants.
- `DB`, `CB`, `GB`, `CC`, `GC`: depth/color buffer and global graphics configuration constants, including redundancy controls, address config, tiling/stencil/depth performance controls, cache eviction points, and EDC/user config registers.
- `GCEA`: graphics client/event access blocks and SDP/UTCL1/L2 reserve, control, status, mode, timeout, and arbiter constants across three visible GCEA blocks.
- `RMI`, `PMM`, `GCR`, `UTCL1`, `GCATCL2`: register memory interface, performance/power monitor, graphics cache request, UTCL1, and ATC/L2 error/client control constants.
- `GCVM`, `GCMC`, `GCVML2`: graphics VM L2, page fault, virtual context, shared PF/VC, context page table, TLB, protection, and fault/status constants.
- `COMPUTE`: compute dispatch, static thread management, resource, scratch, trap, queue, wave restore/save, restart, dispatch ID, and compute user-data/accumulator constants.
- `CP`/`CPC`/`CPG`/`CPF`: command processor, command processor control, graphics pipe, and fetcher constants for rings, queue status, interrupt controls/status, priorities, program-counter starts, VMID reset/preempt/status, suspend context save, and DDID base address low at the chunk boundary.

Visible address-block metadata:

- Continuation of `gc_sqdec` from earlier lines: lines 2471-2573, offsets `0x10bd`-`0x1179`.
- `gc_shsdec`, base `0x9000`: lines 2579-2725, offsets `0x11b8`-`0x1295`.
- `gc_tpdec`, base `0x9400`: lines 2731-2753, offsets `0x12c5`-`0x1304`.
- `gc_gdsdec`, base `0x9700`: lines 2759-2783, offsets `0x1360`-`0x136e`.
- `gc_rbdec`, base `0x9800`: lines 2789-2983, offsets `0x13ac`-`0x147f`.
- `gc_gceadec2`, base `0x9c00`: lines 2989-3033, offsets `0x14a0`-`0x14bf`.
- `gc_spipdec2`, base `0x9c80`: lines 3039-3043, offsets `0x14c0`-`0x14c2`.
- `gc_gceadec3`, base `0x9dc0`: lines 3049-3069, offsets `0x1510`-`0x151a`.
- `gc_rmi_rmidec`, base `0x9e00`: lines 3075-3133, offsets `0x1520`-`0x1543`.
- `gc_pmmdec`, base `0x9f80`: lines 3139-3151, offsets `0x1580`-`0x1586`.
- `gc_utcl1dec`, base `0x9fa0`: lines 3157-3163, offsets `0x1588`-`0x158b`.
- `gc_gcatcl2dec`, base `0xa000`: lines 3169-3191, offsets `0x15a0`-`0x15ad`.
- `gc_gcvml2pfdec`, base `0xa100`: lines 3197-3265, offsets `0x15e0`-`0x1606`.
- `gc_gcvml2vcdec`, base `0xa200`: lines 3271-3675, offsets `0x1620`-`0x16ea`.
- `gc_gcvmsharedpfdec`, base `0xa590`: lines 3681-3719, offsets `0x1704`-`0x1717`.
- `gc_gcvmsharedvcdec`, base `0xa600`: lines 3725-3739, offsets `0x1720`-`0x1727`.
- `gc_gceadec`, base `0xa800`: lines 3745-4001, offsets `0x17a0`-`0x189f`.
- `gc_tcdec`, base `0xac00`: lines 4007-4023, offsets `0x18a0`-`0x1903`.
- `gc_shdec`, base `0xb000`: lines 4029-4679, offsets `0x19a1`-`0x1c1f`.
- `gc_cppdec`, base `0xc080`: lines 4685-4975, offsets `0x1dd5`-`0x1e6b`, continuing past this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated register map:

- Address-block comments introduce contiguous groups of related register constants.
- Each register constant is normally emitted as a pair: `#define mmNAME 0x...` followed by `#define mmNAME_BASE_IDX 0`.
- Groups often contain numbered arrays or stage-specific windows, such as `mmSPI_WF_LIFETIME_LIMIT_0` through `_9`, `mmSPI_WF_LIFETIME_STATUS_0` through `_31`, `mmSPI_SHADER_USER_DATA_<stage>_<n>`, `mmGCVM_CONTEXT<n>_*`, and `mmCOMPUTE_USER_DATA_<n>`.
- Some groups deliberately provide alias names for the same offset. The generated header preserves both semantic names so different driver call sites can use the spelling that matches their hardware block or legacy naming.

Preprocessor include order is the only meaningful "flow": code including this header receives these names before compiling register operations. Consumers combine these offsets with base/index information through AMDGPU register-access macros defined elsewhere.

## State and Data Structures

This chunk does not define mutable C state. Its state is compile-time symbolic state:

- Register-offset macros map symbolic `mm...` names to DWORD-style register offsets such as `0x10bd`, `0x19ac`, or `0x1e6b`.
- Companion `..._BASE_IDX` macros are all `0` in this range and identify the base-index slot expected by the wider ASIC register-access machinery.
- Address-block comments provide generator metadata: logical block name and block base address. The comments are not C API themselves, but they are useful for maintenance, regenerated diff review, and cross-checking against hardware XML/register specifications.
- Repeated macro patterns encode structured hardware register arrays without C arrays, for example VM context page-table low/high pairs, shader-stage user data registers, CP ring priority/register aliases, and per-ME/per-pipe interrupt controls.

Notable duplicate offset aliases visible in this chunk include:

- `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both map to `0x1151`.
- `mmSPI_SHADER_PREF_PRI_ACCUM_*` and `mmSPI_SHADER_USER_ACCUM_*` aliases for PS, VS, ESGS, and LSHS map to the same offsets within each stage.
- `mmCOMPUTE_DESTINATION_EN_SE<n>` aliases `mmCOMPUTE_STATIC_THREAD_MGMT_SE<n>` for SE0-SE3 offsets.
- `mmCOMPUTE_PREF_PRI_ACCUM_<n>` aliases `mmCOMPUTE_USER_ACCUM_<n>` for offsets `0x1bc4`-`0x1bc7`.
- `mmCP_RB0_*` aliases older/generic `mmCP_RB_*` names for base, control, read-pointer address, buffer-size mask, and write-pointer registers.
- `mmCP_ME0_PIPE*_PRIORITY` aliases `mmCP_RING*_PRIORITY`, and `mmCP_ME0_PIPE_PRIORITY_CNTS` aliases `mmCP_RING_PRIORITY_CNTS`.

These duplicate offsets appear intentional in a generated register map and should not be deduplicated mechanically.

## Dependencies

This header segment depends on the surrounding generated register-map header for include guards, earlier/later macro definitions, and block continuity. The file-level include guard `_gc_10_1_0_OFFSET_HEADER` is defined before this chunk and closed after the full file.

Likely consumers depend on these macros through AMDGPU register-access infrastructure, especially code that uses `mmREG` plus `mmREG_BASE_IDX` pairs with helper macros such as register read/write wrappers, indirect register access helpers, or generated shift/mask headers. The companion bitfield definitions are not in this offset header; they are typically provided by matching `_sh_mask.h` headers or driver-local constants.

Semantic dependencies visible from naming:

- SQ/SQC/SPI/COMPUTE constants are consumed by shader setup, trap/debug, thread trace, wave scheduling, and queue/dispatch programming paths.
- GCVM/GCMC/GCVML2 constants are consumed by VM fault handling, VMID/context setup, page table programming, TLB/cache control, and protection-fault diagnostics.
- GDS/DB/CB/GB/CC constants are consumed by graphics block initialization, cache/tiling setup, error reporting, and performance/debug paths.
- CP/CPC/CPG/CPF constants are consumed by ring setup, interrupt handling, queue priority, VMID preemption/reset, suspend/resume context save, and command processor diagnostics.

The numeric offsets also depend on the GC 10.1.0 hardware specification. Driver code must include the register map matching the active ASIC generation; using these values for a different GC generation would program the wrong MMIO offsets.

## Risks and Edge Cases

- This range starts in the middle of `gc_sqdec`; `mmSQ_SHADER_TBA_LO` at line 2469 is outside the chunk, while `mmSQ_SHADER_TBA_HI` is inside. Any per-chunk analysis of TBA/TMA pairs must merge with the previous chunk.
- This range ends on `mmCPC_DDID_BASE_ADDR_LO` without the following `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`, which appears on the next line outside the requested range. This is a chunk-boundary artifact, not a malformed header.
- Alias macros sharing offsets are expected and can represent compatibility names, generic-vs-ring-specific names, or alternate hardware views. Removing or renaming them can break source compatibility even when the numeric offset is unchanged.
- Offset order is mostly increasing within address blocks but includes gaps. Gaps should not be interpreted as missing bugs without comparing against the generated source spec; hardware maps commonly reserve holes.
- Macro names encode hardware semantics but do not encode access width, read/write permissions, reset values, side effects, or bitfields. Consumers must use the matching mask/shift definitions and hardware documentation.
- `BASE_IDX` is uniformly `0` here. That does not prove all GC 10.1.0 blocks are base-index 0 globally; it only describes this generated subset.
- Several register groups contain large numbered windows. Off-by-one edits in these sequences would compile cleanly but misprogram adjacent hardware registers.
- Since this is generated code, hand edits are high-risk. Regeneration from the authoritative ASIC register database is safer than manual changes unless the generator output is known to be wrong.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `gc_sqdec`, including the address-block comment at line 2425 and immediately related macros such as `mmSQ_SHADER_TBA_LO`.
- The next chunk continues `gc_cppdec`, starting with `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`, additional `mmCP_DDID_*` aliases, HPD/DDID/MQD/HQD command processor registers, and the rest of the file.
- Matching bitfield mask/shift definitions for the registers in this offset header are outside this chunk, likely in a sibling generated mask header for GC 10.1.0.
- Runtime users of these constants are outside this header. Cross-file research is needed to identify which AMDGPU modules use specific registers such as `mmSQ_THREAD_TRACE_*`, `mmGCVM_CONTEXT*`, `mmCOMPUTE_*`, or `mmCP_*`.
- The generator or source register database that produced this header is not visible in this chunk, so intentional aliases and reserved gaps can only be inferred from naming and layout, not proven from source metadata here.


### chunk_1ca95146bc26_0003 lines 4976-7442

# Chunk Research: chunk_1ca95146bc26_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`
Line range: 4976-7442

## Scope

This chunk is a generated AMDGPU GC 10.1.0 register-offset header section. It defines preprocessor constants for memory-mapped register names and companion `_BASE_IDX` selectors. There is no executable C logic; the API surface is the macro namespace consumed by AMDGPU register access helpers and by generated mask/shift headers.

The range starts in the middle of a CP/CPC DDID alias pair and continues through command processor, SPI, HPD/HQD, DIDT/CAC, TCP, GDS, graphics context, color/depth, primitive assembly, shader interpolation, scratch, coherency, DMA, RLC, GRBM, and early VGT UMD register offsets.

## APIs Defined In This Chunk

- Each register is exposed as `#define mm<REGISTER_NAME> <offset>`.
- Each visible register normally has a paired `#define mm<REGISTER_NAME>_BASE_IDX <index>`.
- Register offsets are not full byte addresses by themselves. The `_BASE_IDX` value selects the base address block used by AMDGPU register macros.
- The chunk contains 1,217 register-name macros and 1,218 `_BASE_IDX` macros. The extra base-index macro is because line 4976 belongs to `mmCPC_DDID_BASE_ADDR_LO`, whose register offset is on line 4975 outside this chunk.
- `_BASE_IDX` values are `0` through line 5724, then switch to `1` starting with `mmDB_RENDER_CONTROL_BASE_IDX` at line 5730.

Visible address-block comments partition the table:

- `gc_spipdec`, base address `0xc700`, starts at lines 5171-5172 and contains SPI arbitration, wave debug/trap, compute queue reset, and CU resource-reserve registers.
- `gc_cpphqddec`, base address `0xc800`, starts at lines 5289-5290 and contains compute/HPD/HQD queue descriptor, pointer, doorbell, IB, scheduler, dequeue, and atomic/GDS state registers.
- `gc_didtdec`, base address `0xca00`, starts at lines 5437-5438 and exposes DIDT indirect index/data/autoincrement registers.
- `gc_gccacdec`, base address `0xca10`, starts at lines 5447-5448 and exposes GC CAC, DIDT throttle, EDC, power, and CAC indirect registers.
- `gc_tcpdec`, base address `0xca80`, starts at lines 5499-5500 and exposes TCP watchpoint, control, UTCL0, and performance filter registers.
- `gc_gdspdec`, base address `0xcc00`, starts at lines 5541-5542 and exposes GDS VMID, GWS, OA, reset, enhancement, and context-switch counter registers.
- `gc_gfxdec0`, base address `0x28000`, starts at lines 5727-5728 and contains base-index-1 DB/PA/CB/SPI/SX/VGT graphics context registers.
- `gc_gfxudec`, base address `0x30000`, starts at lines 7011-7012 and contains base-index-1 CP counters, doorbells, scratch, append, atomic, semaphore, DMA, coherency, IB, command buffer, metadata, RLC, GRBM, and VGT UMD offsets.

## Register Groups

The opening CP/CPC continuation covers DDID base/cntl aliases, GFX DDID counters and pointers, HPD status/control and OSPRE fence data, GFX HQD/MQD state, CE HQD state, DMA watchpoint registers, job tracking status, ring-buffer active/status registers, RCIU CAM access, UTCL1 status, soft reset, and CPC graphics control.

The SPI block defines scheduling and debug controls: arbitration priority/cycles, WCL pipe percentages for graphics/HP3D/CS0-CS7, wave debug trap controls and data, compute queue reset, and per-CU resource reserve and reserve-enable registers for CU0-CU15.

The HPD/HQD block defines queue programming offsets for compute queues: HPD/MES ROQ offsets, UTCL1 error reporting, MQD base addresses, HQD active/VMID/priority/quantum/PQ/IB/control/status/timer/dequeue fields, context save/restore addresses, doorbells, EOP/rptr reporting, scheduler status/control aliases, and GDS/atomic/preop fields.

The DIDT/CAC/TCP/GDS blocks expose indirect register access, throttling/power/EDC controls, TCP watchpoints/perf filters, and GDS partitioning. The GDS subrange has repetitive VMID0-VMID15 base/size registers, GWS VMID registers, OA VMID registers, reset masks, and shader-stage context-switch counters.

The `gc_gfxdec0` section defines many graphics pipeline context registers under base index `1`: DB render/depth/stencil/HTILE state, PA scissor/window/viewport/clip state, CB target/blend/color state, VGT draw and tessellation state, SPI pixel shader input/interpolation state, SX blend optimization state, and repeated color target descriptors for CB_COLOR0-CB_COLOR7 including base, pitch, slice, view, info, attrib, DCC, CMASK, FMASK, clear words, and extension registers.

The `gc_gfxudec` section defines user/config-facing CP and VGT registers under base index `1`: EOP/stream-out fences, primitive/stat counters, doorbells, scratch registers, append data/fence state, ME/PFP atomic preop state, semaphore/wait registers, CP DMA controls and addresses, coherency controls, IB offsets/preambles, CE/IB/ST/DB command buffer base and size registers, completion status, metadata bases, indirect draw/dispatch addresses, index base/type, GDS backup address, sample status, RLC GPM counters, `mmGRBM_GFX_INDEX`, and the first VGT UMD ring and primitive/index type registers.

## Control Flow

There is no runtime control flow. Preprocessor expansion is linear: each macro binds a symbolic register name to an offset or base-index selector. Include order matters because duplicate macro names would be compile-time conflicts, but this chunk only defines constants.

Driver control flow that uses this header is outside the chunk. Typical consumers pass these symbols to AMDGPU accessors such as register read/write macros, which combine the register offset with a selected MMIO base. The `_BASE_IDX` companion is therefore part of the addressing contract, not optional metadata.

## State And Data Effects

This chunk does not allocate storage or mutate state. Its data effect is compile-time name binding.

The hardware state represented by the constants is broad and stateful when accessed by driver code: queue descriptors and doorbells alter CP scheduling; DB/CB/PA/SPI/VGT registers define graphics pipeline context; GDS and scratch registers affect per-VMID and shader-visible resources; DMA, coherency, semaphore, and wait registers affect synchronization and memory operations. The risks belong to consumers writing these registers, but the register names and base indices here determine which hardware state those consumers touch.

## Dependencies

- Depends on generated-header conventions used across AMDGPU ASIC register files: `mm...` names for register offsets and `mm..._BASE_IDX` names for address-block selectors.
- Depends on the surrounding `gc_10_1_0_offset.h` content for adjacent macros, address-block continuity, include guards, and other GC register ranges.
- Depends on companion headers in the same ASIC register family, especially mask/shift headers, for bitfield meanings. This chunk only gives offsets, not field layout.
- Depends on AMDGPU register-access helpers elsewhere in the Linux DRM AMD driver to interpret offsets and base indices.
- Several address values are intentionally reused across different base-index/address-block contexts. Consumers must combine the offset with the correct base index and register accessor path.

## Risks And Invariants

- The chunk begins at line 4976 with `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`; the matching `mmCPC_DDID_BASE_ADDR_LO` value is line 4975 outside this chunk. Any parser that assumes chunks start on complete register/base pairs will misrepresent this first symbol.
- Base index changes from `0` to `1` at `gc_gfxdec0` line 5730. Mixing base-index-0 and base-index-1 registers with the wrong addressing helper can target the wrong MMIO block.
- Intentional aliases exist and should not be de-duplicated blindly. Examples include `mmCPC_DDID_BASE_ADDR_HI`/`mmCP_DDID_BASE_ADDR_HI`, `mmCPC_DDID_CNTL`/`mmCP_DDID_CNTL`, `mmCP_RB0_ACTIVE`/`mmCP_RB_ACTIVE`, `mmCPG_RCIU_CAM_DATA` and its phase aliases, `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS`, and multiple CP/ME atomic-preop aliases.
- Some numeric offsets repeat across different address blocks, for example DIDT/CAC/TCP/GDS offsets around `0x2020`-`0x20fb` later overlap CP offsets in `gc_gfxudec`. These are not necessarily hardware aliases because the base address block differs.
- Repeated register families such as viewport 0-15, GDS VMID0-15, SPI PS input 0-31, CB color target 0-7, and stream/counter low/high pairs rely on contiguous naming and offsets. Missing or reordered macros could break table-driven code that assumes the generated sequence.
- Low/high address and data pairs must be used together by consumers. This chunk includes many `_LO`/`_HI` pairs for fences, ring pointers, metadata bases, DMA addresses, coherency bases, and indirect draw/dispatch/index addresses.
- Register names with `RESERVED` are still exposed as offsets. Consumers should treat them as hardware-reserved unless another source documents safe use.
- This header provides no type safety. The compiler cannot distinguish read-only status registers, write-only doorbells, index/data windows, counters, or destructive control registers.

## Unresolved Cross-Chunk References

- The address block active before line 4976 is opened in an earlier chunk. The register value for `mmCPC_DDID_BASE_ADDR_LO` is line 4975, just outside this range.
- The chunk ends at `mmVGT_INDEX_TYPE_BASE_IDX`; the following `mmVGT_STRMOUT_BUFFER_FILLED_SIZE_0` and later VGT/GE/WD/IA registers continue in the next chunk.
- Include guards, generated-file provenance, and earlier/later address blocks in `gc_10_1_0_offset.h` are outside this range.
- Bitfield definitions for the registers are not present here and must be resolved through companion mask/shift headers.
- Runtime users that program these registers are outside this chunk, so read/write ordering requirements, locking, reset sequencing, and ASIC-specific workarounds cannot be inferred from this table alone.


### chunk_7ba7bdb1a76f_0004 lines 7443-9947

# Chunk Research: chunk_7ba7bdb1a76f_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`
Line range: 7443-9947

## Scope

This chunk is a generated-style slice of the GFX 10.1.0 register offset header. It defines preprocessor constants for Graphics Core MMIO register offsets and their matching `_BASE_IDX` selector macros. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The requested range contains 2,429 visible `#define mm...` lines: 1,215 register offset macros and 1,214 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `1`. The one-count difference is caused by the last requested line, which defines `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG`; its `_BASE_IDX` is immediately after this chunk.

The chunk begins in the already-open `gc_gfxudec` block, then covers `gc_cprs64dec`, `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, several performance counter decode blocks, `gc_rlcdec`, `gc_rlcrdec`, `gc_rlcsdec`, and the beginning of `gc_pwrdec`.

## APIs And Data Defined

This header exports macro constants used by AMDGPU GFX10 and KFD code to address GC 10.1.0 registers:

- `mm<REGISTER>` gives the register offset value, for example `mmRLC_CNTL 0x4c00`.
- `mm<REGISTER>_BASE_IDX` gives the SOC15 register base index paired with that offset; all visible values are `1`.

Major visible register families:

- Tail of `gc_gfxudec` at base address `0x30000`: draw and geometry front-end registers (`VGT`, `GE`, `WD`, `IA`), raster/scissor trap-screen registers (`PA_SC`, `PA_SU`), shader queue trace userdata and SQC controls (`SQ`, `SQC`), texture address/border-color base registers (`TA`), DB occlusion/Z-pass counters, GDS read/write/atomic registers, GCR and SPI remap registers.
- `gc_cprs64dec` at base `0x32000`: MES/CP program-counter, interrupt vector, scratch, queue, GDS backup, VMID, doorbell, and performance-count control offsets.
- `gc_gusdec` at base `0x33000`: GUS I/O flush/status, ATC VM/TLB, UTCL1, GL1A/GL1C, GL2A/GL2C, TCP, TD, TA, CHA/CHC/CHCG, SX, CB, DB, PA, SPI, SQ, RMI, and GRBM status/control offsets.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: compact GL1, CH, and GL2 control/status/arbiter/steering register blocks.
- `gc_perfddec` and `gc_perfsdec`: low/high data and select/mode registers for per-block performance counters across CPG, CPF, CPC, RLC, TCP, SQ, SQG, GL1, GL2, SPI, SX, TA, TD, CHA/CHC/CHCG, DB, PA, CB, RMI, GRBM, and GUS.
- `gc_gcatcl2*` and `gc_gcvml2*` performance blocks: ATC L2 and GCMC VM L2 performance counter data, select/mode, and control-result registers.
- `gc_rlcdec` at base `0x3b000`: RLC firmware/control/debug, save/restore memory, safe-mode, clock/power-gating, counters, interrupt, CPAXI, GPM, CAM, SERDES, and doorbell monitor offsets.
- `gc_rlcrdec` at base `0x3b800`: RLC SPP CAM and PACE scratch access offsets.
- `gc_rlcsdec` at base `0x3b980`: RLCS decoder, exception/general registers, CGCG/status, SMU clock/status, deep-sleep control, power-gating status/readback, interrupt handshake, WGP status/read, CP/SPM interrupt, bootload, auxiliary, SQTT mode, UTCL2, doorbell, and EDC control offsets.
- Start of `gc_pwrdec` at base `0x3c000`: CGTS shader-array/quad state-machine controls, clock-monitor delay controls, TCC disable/status controls, SPI CGTS clock control, and initial per-WGP/CU SIMD/TATD/TCP power-control registers.

Two visible offset aliases share exact register values:

- `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` both use `0x2801`.
- `mmRLC_GPM_STAT` and `mmRLC_RLCS_GPM_STAT` both use `0x4e6e`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header only makes macro constants available to translation units. There are also no preprocessor branches inside the requested range.

The only ordering is the generated register-map order:

1. Continue the `gc_gfxudec` block that started before line 7443.
2. Define complete or near-complete decode blocks for CP/MES, GUS, GL1, CH, GL2, performance counters, RLC, RLCR, and RLCS.
3. Start the CGTS-heavy `gc_pwrdec` block and stop mid-instance at line 9947.

Runtime sequencing, polling, lock ordering, and register programming decisions are all in consumers such as GFX, gfxhub, SDMA, KFD, and SR-IOV code that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, or synchronize with locks.

The macros indirectly describe hardware state surfaces. When used with register accessor helpers, they can affect or observe:

- draw/dispatch and geometry state through VGT, GE, WD, IA, and CP/MES registers;
- shader trace, shader queue, wave limiting, and SPI configuration state;
- depth/color counters and GDS read/write/atomic state;
- GPU memory translation and cache/TLB behavior through GUS, ATC, UTCL1, GL1, GL2, TCP, and GCMC VM L2 registers;
- performance counter selection, mode, and data readback for many GC subblocks;
- RLC firmware, power management, save/restore, interrupt, clock-gating, and power-gating state;
- CGTS power/clock state for shader arrays, quads, WGPs, CUs, SIMD, TATD, TCP, and TCC disable controls.

Because these are offset definitions only, bit meanings and safe read/write policies must come from the matching shift/mask header and from consumer code.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h` provides the shift and mask definitions corresponding to these offset macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, `gfxhub_v2_0.c`, `mxgpu_nv.c`, `nv.c`, SDMA code, and AMDKFD GFX10/KFD queue-management code include this offset header and/or the matching shift/mask header.
- SOC15 AMDGPU register helpers depend on the `mm...` and `_BASE_IDX` macro pairing to select the correct IP base and offset when issuing MMIO reads/writes.
- The generated header format depends on the external ASIC register database. The source tree alone cannot prove that each numeric offset matches the silicon register specification.
- Consumers must include the correct ASIC-family offset header. These macro names live in the global preprocessor namespace and are not type-checked.

## Risks And Invariants

- The important generated-header invariant is one offset macro plus one `_BASE_IDX` macro for each register. Inside this chunk the final pair is split at the line-range boundary: the offset is visible, while `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG_BASE_IDX` is outside the requested range.
- Every visible `_BASE_IDX` value is `1`. A wrong base index would route accesses through the wrong SOC15 register base even if the offset literal were correct.
- The first line starts in the middle of `gc_gfxudec`; earlier registers in that address block, including CP EOP/draw/dispatch and the beginning of VGT state, are outside this chunk.
- Repetition across performance-counter blocks and CGTS WGP/CU controls makes generation or copy errors hard to spot by name alone. Consumers often differ only by block prefix or counter instance number.
- Alias offsets are intentional-looking but risky for automated analysis: `CP_MES_INTR_ROUTINE_START`/`CP_MES_MTVEC_LO` and `RLC_GPM_STAT`/`RLC_RLCS_GPM_STAT` should not be treated as duplicate-definition mistakes without checking the register database.
- Incorrect offsets in draw, CP/MES, VM/cache, or RLC controls can produce severe failures: bad command processing, failed GPU initialization, broken queue scheduling, incorrect performance data, GPU hangs, or power-management regressions.
- Offset definitions must stay synchronized with `gc_10_1_0_sh_mask.h`; a correct mask applied to the wrong offset is still a hardware programming bug.
- This file contains no access policy metadata. Read-only, write-only, write-one-to-clear, indirect, timing-sensitive, or firmware-owned registers are indistinguishable at this layer.

## Unresolved Cross-Chunk References

- The `gc_gfxudec` address-block comment and base address are before this chunk, at lines 7011-7012; line 7443 starts well into that block.
- Earlier `gc_gfxudec` CP, VGT, and related registers before `mmVGT_STRMOUT_BUFFER_FILLED_SIZE_0` are outside this chunk.
- The `_BASE_IDX` macro for `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG` appears immediately after the requested range, followed by the rest of `gc_pwrdec`.
- Later CGTS WGP/CU power-control entries and any following address blocks are outside this chunk.
- File-level include guards, license/header context, earlier register blocks, later register blocks, and the final `#endif` are outside this range.
- Bit-level fields, reset values, reserved bits, access restrictions, and sequencing requirements require `gc_10_1_0_sh_mask.h`, consumer driver code, and hardware documentation.


### chunk_3747b62c715e_0005 lines 9948-11375

# Chunk Research: chunk_3747b62c715e_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`  
Line range: 9948-11375

## Scope

This chunk is the tail of `gc_10_1_0_offset.h`. It contains preprocessor constants for AMD GC 10.1.0 register offsets and base-index selectors, plus address-block comments and the final `#endif` for the header guard. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The chunk contains 1,385 `#define` directives: 990 offset/value macros and 395 `_BASE_IDX` companion macros. Most `mm*` register macros in this chunk use `_BASE_IDX` value `1`; the `ix*` indirect-register macros generally expose only an index value because their address block is selected by an indirect access path.

## API Surface

The exported API is a set of C preprocessor symbols consumed by AMDGPU register-access code and generated register metadata:

- `mmCGTS_*`, `mmCGTT_*`, and related `mm*` macros expose memory-mapped register offsets in the GC power and clock-gating areas. The chunk begins in the middle of the `gc_pwrdec` address block at `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG_BASE_IDX`.
- `mmCP_*`, `mmGRBM_*`, `mmRLC_*`, `mmSDMA0_*`, `mmSDMA1_*`, `mmGCMC_*`, and `mmGCVM_*` expose hypervisor/decode and virtualization-related offsets under `gc_hypdec`, `gc_sdma0_sdma0hypdec`, `gc_sdma1_sdma1hypdec`, and `gc_gcvmsharedhvdec`.
- `ixGC_CAC_*`, `ixSE_CAC_*`, `ixGLB_*`, `ixSE_*`, `ixSQ_*`, and `ixDIDT_*` expose indirect-register indices for CAC, SPM, SQ wave state, and DIDT control/status blocks.
- `_BASE_IDX` companion symbols identify the register base table index expected by AMDGPU `SOC15_REG_OFFSET`-style accessors or similar generated register helpers.

Important address-block boundaries visible in this chunk:

- Lines 9948-10240: continuation of `gc_pwrdec` from the previous chunk, base address `0x3c000`.
- Lines 10241-10502: `gc_hypdec`, base address `0x3e000`.
- Lines 10503-10532: `gc_sdma0_sdma0hypdec`, base address `0x3e200`.
- Lines 10533-10562: `gc_sdma1_sdma1hypdec`, base address `0x3e280`.
- Lines 10563-10754: `gc_gcvmsharedhvdec`, base address `0x3ea00`.
- Lines 10755-11010: `gccacind`, base address `0x0`.
- Lines 11011-11018: `secacind`, base address `0x0`.
- Lines 11019-11076: `spmglbind`, base address `0x0`.
- Lines 11077-11184: `spmind`, base address `0x0`.
- Lines 11185-11232: `sqind`, base address `0x0`.
- Lines 11233-11375: `didtind`, base address `0x0`, followed by the header guard close.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is limited to macro definition:

- A compiler translation unit that includes this header receives symbolic numeric constants for GC 10.1.0 register access.
- Register access semantics are imposed by consumers outside this file, typically by pairing a macro such as `mmRLC_GPU_IOV_VF_ENABLE` with its `_BASE_IDX` macro or by using an `ix*` macro through an indirect register access path.
- The final `#endif` at line 11375 closes the include guard opened earlier in the file.

## State Model

The state represented here is hardware register-map state, not software state:

- `mmCGTS_SA*_*` and `mmCGTT_*` macros model clock-gating or power-control registers for shader arrays, WGPs, CUs, SIMD lanes, TCP/TATD units, SPI, SQ, SX, TD/TA, GL2, CP, RLC, and other GC subblocks.
- `mmCP_*` macros model command-processor microcode, RAM, instruction-cache base, and MES base/bounds registers.
- `mmRLC_*` macros model RLC virtualization, IOV scheduling, doorbell status, timer, firmware checksum, microcode, scratch, IRAM, SRAM, and GTS-offset registers.
- `mmSDMA0_*` and `mmSDMA1_*` macros model hypervisor-visible SDMA firmware, VM context, active function ID, and reset request registers.
- `mmGCMC_*` and `mmGCVM_*` macros model VM/virtual-function shared state, including FB offset/size per VF, MARC base/relocation/length values, IOMMU controls, ATS controls per VF, and active function ID.
- `ixGC_CAC_*` and `ixSE_CAC_*` macros model clock/activity counter configuration, weights, accumulators, overrides, stall/power-break lookup tables, and fixed-pattern performance counters.
- `ixGLB_*` and `ixSE_*` macros model SPM sample-delay taps for global blocks and shader-engine local blocks.
- `ixSQ_*` macros model SQ debug/wave inspection registers such as wave mode, status, trap status, PC, instruction word, TTMP registers, EXEC mask, scratch, XNACK mask, and interrupt word aliases.
- `ixDIDT_*` macros model DIDT controls for SQ, DB, TD, and TCP, including OCP, stall, tuning, release, weight, EDC, throttle, status, overflow, rolling power delta, and PCC performance counters.

## Dependencies and Integration Points

This header depends only on C preprocessing and the include guard defined outside this chunk. Its values are part of the generated AMDGPU ASIC register contract for GC 10.1.0 and are expected to stay consistent with sibling generated headers such as shift/mask definitions and register-name tables for the same IP block.

Downstream dependencies are likely AMDGPU driver code that uses these symbols with MMIO or indirect-register helpers. The distinction between `mm*` and `ix*` naming is important: `mm*` offsets are register offsets in a selected base block, while `ix*` values are indices within an indirect block selected by separate access machinery. Misusing an `ix*` macro as an MMIO offset, or ignoring an `_BASE_IDX` companion macro for `mm*` symbols, would route accesses to the wrong hardware location.

Several symbols intentionally alias the same numeric offset:

- `mmCP_ME_RAM_RADDR` and `mmCP_ME_RAM_WADDR` both map to `0x5816`.
- `mmCP_MES_IC_BASE_LO` and `mmCP_MES_MIBASE_LO` both map to `0x5850`; similar MES IC/DC and MI/MD aliases appear nearby.
- `mmGRBM_CAM_*` and `mmGRBM_HYP_CAM_*` aliases share offsets.
- `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`.

These aliases are part of the register naming contract and should not be deduplicated mechanically without checking consumer expectations.

## Risks

- The chunk starts at line 9948 with `_BASE_IDX` for `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG`, whose value macro is line 9947 in the previous chunk. A merge step must preserve that pair across chunk boundaries.
- The file is generated-style data. Manual edits risk silent hardware access regressions because the compiler will not validate that offsets match the ASIC register specification.
- Repetitive sequential blocks, especially per-VF ranges `VF0` through `VF31` and per-WGP/per-SA clock-gating sequences, are vulnerable to off-by-one or copy/paste drift if regenerated incorrectly.
- Aliased symbols with identical values may look redundant to generic cleanup tools but can encode different access semantics or public names used by consumers.
- `ix*` indirect offsets share a base address comment of `0x0`; their actual access path depends on indirect-index machinery outside this header. Treating the comments as MMIO base addresses would be misleading.
- The final `#endif` means this chunk owns the physical end of the header; truncation or failed merge at this point would break all includers.

## Unresolved Cross-Chunk References

- The `gc_pwrdec` address-block header and base address are above this chunk at lines 9905-9906, so the first 291 macros in this chunk must be interpreted as a continuation of that block.
- Line 9948 is only the `_BASE_IDX` companion for a macro defined at line 9947, outside this chunk.
- The include guard opening and any file-level generated provenance comments are outside this chunk.
- Consumers of these macros, and any matching bitfield shift/mask definitions, are outside this file slice and must be consulted to determine read/write semantics, reset values, field meanings, and whether aliases are used interchangeably or intentionally in different code paths.

