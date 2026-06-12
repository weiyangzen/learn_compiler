# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_14900b11ed45_0001: lines 1-2945
- chunk_d37e5cbda7c1_0002: lines 2946-5888
- chunk_b1d64c6fb319_0003: lines 5889-7275

## Synthesized Findings

### chunk_14900b11ed45_0001 lines 1-2945

# Chunk Research: chunk_14900b11ed45_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`
Line range: 1-2945

## Scope

This chunk is the opening slice of the generated GC 10.3.0 default-value header. It contains the AMD MIT-style license, opens the `_gc_10_3_0_DEFAULT_HEADER` include guard, and defines generated C preprocessor constants for reset/default values of Graphics Core registers.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or register offsets. Visible address blocks cover SDMA0 and SDMA1, GRBM, CP decode, primitive assembly, SQ/SPI shader blocks, texture/data-share/render-backend blocks, GCEA/RMI/GCR/UTCL1, GCVM L2 and context programming, shared GCVM aperture controls, shader-stage and compute state, CP packet processor and HQD state, DIDT/CAC/throttle controls, TCP watches, GDS partitioning, and the beginning of `gc_gfxdec0` context/render state. The chunk ends mid-`gc_gfxdec0` viewport-register sequence after `mmPA_CL_VPORT_XOFFSET_15_DEFAULT`; the remaining viewport 15 fields and later context defaults are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>_DEFAULT`, plus the include guard macro.
- Lines 1-2945 contain 2,827 `#define` directives: 2,826 default-value macros plus the include guard.
- The default macros hold 32-bit literal reset/default values, for example `mmSDMA0_POWER_CNTL_DEFAULT 0x40000050`, `mmGRBM_CNTL_DEFAULT 0x00000018`, `mmGCVM_L2_CNTL_DEFAULT 0x00080602`, `mmCP_HQD_PERSISTENT_STATE_DEFAULT 0x0be05301`, and `mmPA_SC_RASTER_CONFIG_DEFAULT 0x2a00126a`.
- There are no address or bitfield definitions here. Register offsets are supplied by `gc_10_3_0_offset.h`, while masks and shifts are supplied by `gc_10_3_0_sh_mask.h`.

Major visible register families include:

- SDMA0 and SDMA1 defaults: global timestamp, power/clock/control, chicken bits, GB address config, status/EDC/atomic/UTCL1/TLBI state, scratch/timestamp/queue reset, and per-ring queue defaults for GFX, PAGE, and RLC0-RLC7. Most queue base, pointer, doorbell, CSA, and mid-command defaults are zero; ring-control and polling/AQL controls have nonzero defaults such as `0x80840000`, `0x80040000`, `0x00403000`, and `0x00004000`.
- GRBM and CP decode defaults: graphics register bus manager control/status/trap/scratch fields and command processor status, free-count, instruction pointer, queue threshold, ROQ/STQ/MEQ availability, and micro-engine control defaults.
- Geometry, raster, shader, and texture blocks: PA/VGT/WD/GE setup, SQ/SQC/LDS/thread-trace/watch defaults, SPI/SX shader-processor limits and lifetime counters, TD/TA texture defaults, and TC/TCP status/watch/perf filter defaults.
- Memory and cache fabric blocks: GDS control/protection defaults, DB/CB/render-backend cache and watermark defaults, GCEA arbitration and priority maps, RMI XBAR/UTCL1/scoreboard defaults, GCR/PMM controls, UTCL1 controls, GCVM L2 controls, GCVM context registers, invalidation engines, and shared VM aperture/FB/AGP/system-address defaults.
- Shader-stage and compute register defaults: PS/VS/GS/HS/LS shader program addresses/resources/user-data/accumulator defaults, compute dispatch dimensions, dispatch packet/scratch/program addresses, resource limits, per-SE thread-management masks, relaunch/wave restore fields, and compute user data.
- CP packet processor and HQD defaults: RB bases, controls, read/write pointers, doorbell ranges, VMIDs, interrupts, ECC, priorities, context counts, suspend/DDID/HPD/HQD state, DMA watch registers, timestamp offsets, CP GCR/soft-reset controls, SPI scheduling/resource-reserve registers, and compute HQD queue/EOP/context-save defaults.
- Power and partitioning defaults: DIDT indirect access, GC CAC/EDC/throttle/hysteresis controls, GDS VMID base/size/GWS/OA/ctxsw registers, and early `gc_gfxdec0` depth/color/scissor/viewport/raster/context defaults.

## Control Flow

There is no runtime control flow in this header. It affects execution only through macro expansion in consuming C code.

The typical consuming flow is:

1. A GC 10.3.0 implementation file includes `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, and this default header.
2. The driver reads a register, starts from a generated `mm<REGISTER>_DEFAULT`, or combines both.
3. `REG_SET_FIELD`/`REG_GET_FIELD` and SOC15 register helpers use the matching offset and mask headers to write or interpret hardware registers.
4. The resulting values initialize or restore hardware state during GPU bring-up, VM hub setup, queue setup, reset, suspend/resume, or fault handling.

A concrete visible consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, which includes this header and uses defaults such as `mmGCVM_L2_CNTL3_DEFAULT`, `mmGCVM_L2_CNTL4_DEFAULT`, `mmGCVM_L2_CNTL5_DEFAULT`, and protection-fault enable default fields while programming the GCVM/GFXHUB path.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to seed or compare hardware register state.
- Consumer-visible state includes SDMA rings and queue state, CP/MEC/HQD queue state, command processor interrupts and doorbells, shader dispatch/user-data registers, compute dispatch registers, graphics context registers, GCVM L2/context/invalidation state, GDS VMID partitioning, cache/arbiter/watermark controls, render-backend/depth/color state, and performance/watch/debug counters.
- Many zero defaults are semantically meaningful: they represent disabled queues, unmapped bases, inactive watchpoints, cleared status, empty user data, and reset context state.
- Nonzero defaults encode hardware reset policy. Examples include SDMA control/status defaults, CP/HQD queue-control defaults, VM context enable/default values, GDS size and GWS allocation defaults, raster config, and cache/arbitration tuning constants.

## Dependencies

- Direct include observed in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`.
- Matching register offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`.
- Matching field-definition dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`.
- Register access depends on SOC15/AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_FIELD15`, and field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- Neighbor generated default headers such as `gc_10_1_0_default.h` and `gc_9_0_default.h` define related ASIC contracts. They are useful for comparison, but this file is the GC 10.3.0-specific default contract.
- The authoritative generator or register database is outside this chunk; this file should be treated as generated hardware data rather than hand-authored policy code.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a default literal can silently alter hardware initialization while preserving compilation.
- Macro names are part of the API. Token-pasting or direct consumers depend on exact `mm` prefixes, register names, instance numbers, and `_DEFAULT` suffixes.
- Offset, mask, and default headers must remain synchronized by ASIC generation. A default macro from this header paired with a register or field definition from another GC revision can produce plausible but wrong programming.
- Repeated SDMA queue blocks and VM/context/invalidation blocks are intentionally regular. Copy/paste or generated-index mistakes can compile while applying one queue/context's default to another hardware instance.
- Many aliases and repeated values are expected because large groups reset to zero or share default policy. Duplicate-value checks are not sufficient to identify errors.
- This chunk is not a standalone complete header: the include guard closes later in the file, and the requested range cuts through the `gc_gfxdec0` block after `mmPA_CL_VPORT_XOFFSET_15_DEFAULT`.
- Manual edits are high risk. Regeneration from the hardware register source is safer unless a patch explicitly documents a hardware-default correction.

## Unresolved Cross-Chunk References

- The rest of `gc_10_3_0_default.h` after line 2945 contains the remaining viewport 15 defaults (`YSCALE`, `YOFFSET`, `ZSCALE`, `ZOFFSET`), user clip-plane defaults, later SPI input/control, context, and other GC defaults, plus the closing `#endif`.
- Field-level meaning for each default requires `gc_10_3_0_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require `gc_10_3_0_offset.h` and SOC15 base-address machinery, which are outside this chunk.
- Runtime behavior is implemented in consumers such as GFXHUB, SDMA, GFX/CP/MEC, VM, reset, power-management, and queue setup code; this chunk only supplies generated default constants.
- The hardware register generator or database that explains block order, omitted defaults, and specific nonzero reset values is not visible in this chunk.


### chunk_d37e5cbda7c1_0002 lines 2946-5888

# Chunk Research: chunk_d37e5cbda7c1_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`
Line range: 2946-5888

## Scope

This chunk is a middle slice of the generated AMD GC 10.3.0 register-default header. It contains C preprocessor constants named `mm*_DEFAULT`, each mapping one generated graphics, cache, VM, RLC, hypervisor, PSP, or SDMA register symbol to its reset/default value.

The range is data-only. It contains no structs, enums, functions, inline helpers, loops, conditionals, or executable statements. It starts in the middle of the preceding graphics register area at `mmPA_CL_VPORT_YSCALE_15_DEFAULT`, continues through many complete `// addressBlock:` sections, and ends inside `gc_sdma3_sdma3dec` at `mmSDMA3_AQL_STATUS_DEFAULT`. The include guard and file license are outside this chunk, and the closing `#endif` is later in the file.

Visible address-block boundaries include `gc_gfxudec`, `gc_cprs64dec`, `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, SDMA0-3 performance blocks, `gc_perfsdec`, GCVML2 performance/privilege blocks, `gc_grtavfsdec`, `gc_rlcdec`, `gc_rlcrdec`, `gc_rlcsdec`, `gc_pwrdec`, `gc_hypdec`, SDMA0-3 hypervisor blocks, `gc_gcvmsharedhvdec`, `gc_pspdec`, `gc_gcvml2pspdec`, full `gc_sdma2_sdma2dec`, and the start of `gc_sdma3_sdma3dec`.

## APIs And Data Defined

- The public surface is 2,836 visible `#define` macros with names shaped as `mm<REGISTER>_DEFAULT`.
- The macro values are 32-bit hexadecimal defaults, usually `0x00000000`, with important non-zero reset values for selected control/status registers.
- These macros are not offsets or masks. They are default register values paired with the sibling generated headers `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
- The early part of the chunk completes graphics pipeline state defaults: viewport/user-clip-plane registers, SPI pixel shader inputs and shader output formats, SX blend controls, CB blend/color controls, VGT draw/tessellation/streamout registers, DB/PA/SC state, GDS and OA counters, shader program registers, and CP/GRBM/GFX user registers.
- `gc_cprs64dec` defines CP MES defaults, including program-counter, control, pipe priority, process quantum, GP, scratch, and debug register defaults.
- `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec` define GPU memory/cache arbitration, cache-control, pipe-steering, DRAM-burst, error/status, and address-match defaults.
- `gc_perfddec` and `gc_perfsdec` define repeated performance counter select, select1, low/high result, control, and result-control defaults for CPG/CPC/CPF/CP, SPI, SQ, GCEA, SX, TCP, GL2C/GL2A, GL1C/GL1A, CHC/CHA/CHCG, GUS, GCVML2, SDMA, RLC SPM, and RMI families.
- `gc_rlcdec`, `gc_rlcrdec`, and `gc_rlcsdec` define RLC microcontroller/power-management defaults: RLC control/status, GPM timers, load-balancing masks, power-gating masks and delays, SPM accumulation state, doorbell controls, interrupt disables, UTCL1/UTCL2 controls, RLCS exception/auxiliary registers, clock controls, and scheduler/status defaults.
- `gc_hypdec`, SDMA hypervisor blocks, `gc_gcvmsharedhvdec`, `gc_pspdec`, and `gc_gcvml2pspdec` define virtualization, IOV, VM, protected register, PSP, firewall, and GCVM L2 ID/IOMMU defaults.
- `gc_sdma2_sdma2dec` defines a complete SDMA2 default map for public SDMA engine registers plus GFX, PAGE, and RLC0-RLC7 queue contexts.
- `gc_sdma3_sdma3dec` begins the matching SDMA3 default map and is incomplete in this chunk.

Representative non-zero values visible in this chunk include:

- Graphics setup defaults such as `mmPA_SC_MODE_CNTL_1_DEFAULT 0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT 0x000000ff`, `mmGRBM_GFX_INDEX_DEFAULT 0xe0000000`, and `mmPA_SC_SCREEN_EXTENT_*` min/max values.
- CP/MES defaults such as `mmCP_MES_PRGRM_CNTR_START_DEFAULT 0x00000800`, `mmCP_MES_CNTL_DEFAULT 0x40000000`, pipe priority defaults of `0x00000002`, and process quantum defaults of `0x00000008`.
- Cache/fabric defaults such as `mmGUS_*PRI*`, `mmGL2C_CTRL_DEFAULT 0xf37fff7f`, `mmGL2C_CTRL2_DEFAULT 0x1402002f`, and `mmGL2_PIPE_STEER_*_DEFAULT 0x32103210`.
- Performance selector sentinels such as `0x000fffff`, `0x000003ff`, `0x0000ffff`, and result-control defaults such as `0x04000000`.
- RLC defaults such as `mmRLC_CNTL_DEFAULT 0x00000001`, timer interval defaults of `0x00000063`, all-WGP masks of `0xffffffff`, and doorbell controls of `0x00260000`.
- Virtualization and hypervisor defaults such as SDMA context register type masks `0xfffdf79f`, `0x003fbcff`, `0x00000fff` and public register type masks `0xf4000000`, `0x30003882`, `0x5c46e880`, `0x20000004`.
- SDMA2/SDMA3 engine defaults such as `POWER_CNTL 0x40000050`, `CNTL 0x000000c2`, `STATUS_REG 0x46dee557`, `UTCL1_CNTL 0xd0000191`, `TLBI_GCR_CNTL 0x40180454`, queue `RB_CNTL` defaults `0x80840000` for GFX/PAGE and `0x80040000` for RLC queues, `IB_CNTL 0x00000100`, and `RB_AQL_CNTL 0x00004000`.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants after inclusion.

The typical consuming flow is:

1. GC 10.3.0 code includes `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, and `gc_10_3_0_default.h`.
2. Register helper code uses offset macros to address MMIO registers and mask/shift macros to update fields.
3. Default macros may seed register programming, reset/restoration tables, MQD/context setup, or validation against hardware reset expectations.
4. Runtime code writes derived values to hardware with SOC15/AMDGPU register helpers; this header only supplies constants used by that later code.

Incorrect defaults can change runtime behavior indirectly by causing initialization code to preserve, seed, or compare against the wrong hardware state, especially for queue controls, RLC power management, VM/IOV masks, performance counters, and SDMA contexts.

## State And Data Effects

- This chunk has no mutable software state and performs no hardware reads or writes by itself.
- Its constants describe reset/default state for GC 10.3.0 MMIO registers.
- Hardware state represented by this range includes rasterization/viewport/shader/CB/DB/VGT state, CP/MES state, global data share state, graphics cache and fabric arbitration state, performance counter programming, RLC firmware/power/doorbell/interrupt state, virtualization and protected access state, GCVM/UTCL translation state, PSP-visible GCVM controls, and SDMA2/SDMA3 engine and queue state.
- Many defaults are replicated across instances or queues. SDMA2 has repeated GFX, PAGE, and RLC0-RLC7 queue register shapes, and the SDMA3 block starts with the same engine-wide pattern.
- Non-zero defaults are semantically important. Values such as all-ones masks, performance-counter sentinel selects, queue status values, doorbell controls, and cache/UTCL control bits should not be normalized to zero by tooling.
- Address-block comments are not executable, but they document register ownership and help consumers or generators keep default values aligned with offset and mask headers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c` directly includes `gc/gc_10_3_0_default.h` together with `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
- The sibling generated headers `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h` provide the register addresses and field masks/shifts needed to make these default values actionable.
- Runtime register access depends on AMDGPU/SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `REG_SET_FIELD`/`REG_GET_FIELD` style mask helpers in consuming code.
- Field semantics for each default value are external to this chunk and require the matching mask header plus hardware documentation or generated register database.
- Neighbor GC default headers such as `gc_9_0_default.h` and `gc_10_1_0_default.h` contain similar macro families and can be useful comparisons, but this file is the GC 10.3.0 contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A changed default can silently alter low-level hardware initialization while leaving C compilation unaffected.
- Macro names are part of a token-pasting API. Renaming, reordering suffixes, or changing instance numbers can break generated register table code or compile-time references.
- Zero defaults are common but not proof that a register is unimportant. Many zero-valued registers are programmable addresses, write pointers, scratch data, queue bases, counters, or status latches that must reset cleanly.
- Repeated SDMA queue blocks are intentionally similar. Mechanical edits must preserve per-queue prefixes such as `GFX`, `PAGE`, and `RLC0` through `RLC7`; copying a value to the wrong queue macro would compile but describe the wrong hardware context.
- Performance counter defaults use repeated sentinel values such as `0x000fffff` and `0x000003ff`. Validators should treat those as generated reset values rather than suspicious out-of-range event selections.
- All-ones masks in RLC, GCVM, GL2, and IOV defaults are intentional generated values in this chunk and should not be simplified.
- The requested slice starts and ends mid-file. Chunk-local completeness checks will see partial families at both boundaries.
- Because this is generated ASIC data, hand edits are higher risk than regeneration from the authoritative register database unless a patch is tied to a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 2946 contain the file license, include guard, earlier SDMA0/SDMA1 and graphics/default families, and the beginning of the register family that this chunk enters mid-stream.
- The beginning of this chunk is a continuation from earlier `PA_CL_VPORT_*` definitions; viewport indices 0-14 and preceding graphics defaults are outside this requested range.
- Lines after 5888 contain the rest of `gc_sdma3_sdma3dec`, including SDMA3 queue defaults after `mmSDMA3_AQL_STATUS_DEFAULT`, later address blocks, and the closing include guard.
- Field-level meaning of each bit in non-zero defaults is unresolved inside this chunk; it depends on `gc_10_3_0_sh_mask.h` and hardware register documentation.
- Absolute MMIO targets are unresolved from this default header alone; they require `gc_10_3_0_offset.h`, SOC15 base-index data, and the register access macros used by consumers.
- Runtime paths that decide when defaults are written, compared, or overridden are outside this header, mainly in AMDGPU GC/GFXHUB, SDMA, RLC, VM, virtualization, and queue-management code.


### chunk_b1d64c6fb319_0003 lines 5889-7275

# Chunk Research: chunk_b1d64c6fb319_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`  
Line range: 5889-7275

## Scope

This chunk is the final chunk of `gc_10_3_0_default.h`. It contains C preprocessor `#define` constants for GC 10.3.0 register reset/default values, starting in the tail of the `mmSDMA3_*` block and continuing through several indirect address blocks: `gccacind`, `secacind`, `spmglbind`, `spmind`, `grtavfsind`, `spiind`, `sqind`, and `didtind`. The chunk ends with the file's closing `#endif`.

There are no functions, structs, enums, inline helpers, loops, or runtime branches in this range. The exported surface is a large set of macro names ending in `_DEFAULT`, each expanding to a 32-bit hexadecimal literal.

## APIs And Exports

- `mmSDMA3_*_DEFAULT` macros cover SDMA3 engine defaults visible from this chunk. The range begins with top-level SDMA3 defaults such as `mmSDMA3_EA_DBIT_ADDR_INDEX_DEFAULT`, `mmSDMA3_TLBI_GCR_CNTL_DEFAULT`, `mmSDMA3_CLOCK_GATING_REG_DEFAULT`, status/scratch/timestamp defaults, and then exports queue-context groups.
- `mmSDMA3_GFX_*_DEFAULT`, `mmSDMA3_PAGE_*_DEFAULT`, and `mmSDMA3_RLC0_*_DEFAULT` through `mmSDMA3_RLC7_*_DEFAULT` provide default values for SDMA3 graphics, page, and RLC ring contexts. Each context repeats the same register-shape family: ring buffer control/base/read pointer/write pointer, write-pointer polling control/address, indirect-buffer control/base/size/offset/read pointer, skip/context/status/doorbell/watermark/CSA/preempt/dummy/AQL/minor-pointer/mid-command registers.
- `ixPCC_*`, `ixPWRBRK_*`, `ixEDC_*`, `ixGC_CAC_*`, `ixRELEASE_*`, `ixSTALL_*`, `ixFIXED_PATTERN_*`, and `ixHW_LUT_UPDATE_STATUS_DEFAULT` belong to `// addressBlock: gccacind`. These are clock/activity-control and power-break/stall-pattern defaults plus a large GC CAC weight/accumulator/override table.
- `ixSE_CAC_*_DEFAULT` belongs to `// addressBlock: secacind`, exposing a small per-shader-engine CAC ID/control/override group.
- `ixGLB_*_SAMPLEDELAY_DEFAULT` belongs to `// addressBlock: spmglbind`, exporting global SPM sample-delay defaults for CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/CHC/ATCL2/VML2/SDMA/GL2/EA blocks.
- `ixSE_*_SAMPLEDELAY_DEFAULT` belongs to `// addressBlock: spmind`, exporting per-SE and per-SA sample-delay defaults, including SA0/SA1 WGP-specific TA/TD/TCP sample delays.
- `ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG165_DEFAULT` belong to `// addressBlock: grtavfsind`. These are sequential register defaults for the RTAVFS indexed block, with a long alternating pattern followed by nonzero tuning constants near the end.
- `ixSA_WGP_BLK_ID_DEFAULT` belongs to `// addressBlock: spiind`.
- `ixSQ_WAVE_*_DEFAULT` and `ixSQ_INTERRUPT_WORD_*_DEFAULT` belong to `// addressBlock: sqind`, exporting shader queue wave/debug state defaults, temporary register defaults, execution mask defaults, and interrupt word defaults.
- `ixDIDT_SQ_*_DEFAULT`, `ixDIDT_DB_*_DEFAULT`, `ixDIDT_TD_*_DEFAULT`, and `ixDIDT_TCP_*_DEFAULT` belong to `// addressBlock: didtind`, exporting dynamic-inductive-droop/throttling default controls for SQ, DB, TD, and TCP units. The block also ends with per-unit `ixDIDT_*_STALL_EVENT_COUNTER_DEFAULT` macros.

These macros are intended as include-time constants for other AMDGPU register tables or initialization code. Because they are preprocessor definitions, consumers see them by including this header; there is no symbol linkage.

## Control Flow

This chunk has only declarative macro definitions and address-block comments. There is no executable control flow. The only compile-time structure is:

1. Continue a preexisting SDMA3 default macro sequence from an earlier chunk.
2. Define repeated SDMA3 queue-context default groups for GFX, PAGE, and RLC0-RLC7.
3. Switch between indexed register address blocks using comments generated as `// addressBlock: ...`.
4. Emit families of `_DEFAULT` macros for each block.
5. Close the include guard with `#endif` at line 7275.

Ordering is still semantically important for generated-header review and merge validation: the sequence groups register defaults by hardware address block and by register-family order. Downstream code normally refers to macros by name rather than by scanning order, but regeneration diffs and table consistency checks may assume the generated ordering remains stable.

## State And Data Model

The state represented here is hardware reset/default register state for the AMD GC 10.3.0 ASIC register set. The data model is simple but dense:

- Macro name pattern: `<register_name>_DEFAULT`.
- Macro value pattern: unsigned hexadecimal register default literal, mostly 32-bit values.
- Register namespace prefix distinguishes access path and block:
  - `mm*` for memory-mapped register names, here the tail of `mmSDMA3`.
  - `ix*` for indexed register names, here CAC/SPM/RTAVFS/SPI/SQ/DIDT blocks.
- Comment markers identify address blocks but do not affect compilation.

Important state families visible in the chunk:

- SDMA3 queue state: Most per-queue defaults are zero, but control/status defaults encode nonzero reset values. Examples include ring controls using `0x80840000` for GFX/PAGE and `0x80040000` for RLC queues, write-pointer polling controls using `0x00403000`, indirect-buffer controls using `0x00000100`, context status values such as `0x00000005` for GFX and `0x00000004` for PAGE/RLC contexts, dummy register defaults of `0x0000000f`, and AQL controls of `0x00004000`.
- GC CAC state: `ixGC_CAC_CNTL_DEFAULT` is nonzero, many weight macros use `0x00010001` or `0x00000001`, accumulator and override registers default to zero, and lookup/performance-counter defaults are zero. This block models power/activity accounting baselines across many graphics subblocks.
- SPM sample-delay state: Global and shader-engine sample-delay defaults are all zero in this chunk, creating a clear generated table of delay slots without enabling offsets by default.
- RTAVFS state: `ixRTAVFS_REG0` through `ixRTAVFS_REG127` alternate between `0x01000000` on even-numbered registers and zero on odd-numbered registers. Registers 128-165 include several nonzero tuning/default constants, including `REG134`, `REG135`, `REG136`, `REG138`, `REG144`, `REG146`, `REG147`, `REG149` through `REG159`, `REG161`, and `REG162`.
- SQ wave state: All visible wave, temporary, execution, and interrupt-word defaults are zero.
- DIDT state: SQ/DB/TD/TCP control groups share common defaults for `CTRL0`, `CTRL1`, `CTRL2`, stall control, tuning, auto-release, stall patterns, EDC controls, and counters. TCP differs from SQ/DB/TD in `CTRL_OCP_DEFAULT`, using `0x0000ffff` where the other three visible units use `0x000000ff`.

## Dependencies

This chunk depends on the outer header context for:

- The include guard opened in an earlier line and closed by the `#endif` at line 7275.
- The generated naming convention shared with earlier chunks of `gc_10_3_0_default.h`.
- Corresponding register offset/name headers in the same AMDGPU ASIC register tree, usually included by driver code alongside default-value headers. This chunk only provides defaults; it does not define register addresses or field masks.
- Consumers in AMDGPU GC/IP initialization and register-table code that include this header and use exact macro names.

There are no local include directives or direct C dependencies in this range.

## Risks And Fragility

- This file is likely generated from hardware register specifications. Manual edits to a single macro value can silently change GPU initialization or power-management behavior without compiler warnings.
- The SDMA3 queue-context groups are highly repetitive. Copy/paste or generator drift can create one-off mismatches between GFX/PAGE/RLC queues, especially for nonzero defaults such as ring controls, context status, write-pointer polling, IB control, dummy register, and AQL control.
- The `ixRTAVFS_REG*` sequence is opaque by name. Nonzero values near the tail cannot be understood from this chunk alone, so incorrect changes may not be obvious during review.
- Address-block comments are nonsemantic to the compiler but important for human and generated-table structure. Moving macros across block comments can mislead maintainers even if the C preprocessor accepts the file.
- The final `#endif` belongs to an include guard outside this chunk. Any chunk merge that drops or duplicates it will break compile behavior for the entire header.
- The `ixDIDT_*` groups are almost identical but not completely identical; TCP's `CTRL_OCP_DEFAULT` differs from SQ/DB/TD. A mechanical normalization pass could accidentally erase that unit-specific default.
- Since all exports are macros, duplicate definitions from other generated headers or earlier chunks would be caught only as preprocessor redefinition warnings/errors depending on build flags and include order.

## Unresolved Cross-Chunk References

- The start of this chunk is not the start of the SDMA3 section. Earlier `mmSDMA3_*` base/control/default macros and possibly SDMA0-SDMA2 default blocks are in previous chunks and are needed to compare SDMA instance symmetry.
- The file's include guard name and any header-level comments/licensing are outside this chunk. The closing `#endif` at line 7275 can only be fully interpreted with the first chunk.
- Corresponding register address and bitfield headers are not in this file chunk. Meaning for values such as `0x40180454`, `0x80840000`, CAC weights, RTAVFS tail constants, and DIDT control fields requires cross-file research in the matching `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, or generated register specification sources.
- The merge report should verify whether chunk 0002 ends immediately before `mmSDMA3_EA_DBIT_ADDR_INDEX_DEFAULT` or whether the SDMA3 top-level block is split across chunks in a way that needs a continuity note.
- The chunk report does not mark checklist state. `Docs/researches/chunk_manifest.tsv` and `Docs/researches/blueprint_checklist.md` still require the main/guard workflow to reconcile this output.

