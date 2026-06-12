# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a42a166d4d1f_0001: lines 1-4331
- chunk_6f5c46665630_0002: lines 4332-8717
- chunk_1d95d98d5a02_0003: lines 8718-12821

## Synthesized Findings

### chunk_a42a166d4d1f_0001 lines 1-4331

# Chunk Research: chunk_a42a166d4d1f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 1-4331

## Scope and Purpose

This chunk is the opening portion of the AMD GFX 6.0 shader/register mask header. It contains the license header, include guard `GFX_6_0_SH_MASK_H`, and a generated-style sequence of C preprocessor constants for hardware register bitfields. The exported contract is entirely macro-based: each visible register field is represented by a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant.

No functions, structs, enums, or executable logic are defined in this chunk. The header is consumed by Southern Islands / GFX6 AMDGPU and power-management code together with address headers such as `gca/gfx_6_0_d.h`. The address header supplies register offsets like `mmGB_ADDR_CONFIG`; this mask header supplies field encodings used to clear, set, or decode fields inside those registers.

## API Surface

The chunk exports preprocessor macros for these main register families:

- Header guard and initial debug read field: `GFX_6_0_SH_MASK_H`, `BCI_DEBUG_READ__DATA`.
- Color buffer blend state: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, plus constant blend color registers `CB_BLEND_ALPHA`, `CB_BLEND_BLUE`, `CB_BLEND_GREEN`, and `CB_BLEND_RED`.
- Color buffer render targets: repeated `CB_COLOR0_*` through `CB_COLOR7_*` field groups for `ATTRIB`, `BASE`, clear words, `CMASK`, `FMASK`, `INFO`, `PITCH`, `SLICE`, and `VIEW`.
- Color buffer global control/debug/performance state: `CB_COLOR_CONTROL`, `CB_DEBUG_BUS_13` through `CB_DEBUG_BUS_18`, `CB_HW_CONTROL*`, `CB_PERFCOUNTER*`, `CB_SHADER_MASK`, and `CB_TARGET_MASK`.
- Shader/backend configuration and clock-gating controls: `CC_GC_SHADER_ARRAY_CONFIG`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `CC_RB_REDUNDANCY`, `CC_SQC_BANK_DISABLE`, `CGTS_*`, and `CGTT_*` clock control registers for BCI, CP, GDS, IA, PA, PC, RLC, SC, SPI, SQ, SX, TCI, TCP, and VGT blocks.
- Clipper debug state: `CLIPPER_DEBUG_REG00` through `CLIPPER_DEBUG_REG19`.
- Compute dispatch/programming state: `COMPUTE_DIM_*`, `COMPUTE_DISPATCH_INITIATOR`, `COMPUTE_NUM_THREAD_*`, `COMPUTE_PGM_*`, `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_START_*`, `COMPUTE_STATIC_THREAD_MGMT_SE*`, `COMPUTE_TBA/TMA`, `COMPUTE_TMPRING_SIZE`, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, and `COMPUTE_VMID`.
- Command processor state: many `CP_*` masks for CE/ME/PFP queues, DMA commands, coherency control, interrupts and ring state, microcode access, performance counters, scratch registers, semaphores, stream-out counters, and primitive/invocation counters.
- Depth buffer and stencil state: `DB_ALPHA_TO_MASK`, `DB_CGTT_CLK_CTRL_0`, `DB_COUNT_CONTROL`, `DB_DEBUG*`, `DB_DEPTH_*`, `DB_EQAA`, `DB_HTILE_*`, `DB_PERFCOUNTER*`, `DB_RENDER_*`, `DB_SHADER_CONTROL`, `DB_STENCIL*`, `DB_SUBTILE_CONTROL`, `DB_WATERMARKS`, `DB_Z_*`, and z-pass counters.
- Global graphics tiling/configuration state: `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_EDC_MODE`, `GB_GPU_ID`, and `GB_TILE_MODE0` through `GB_TILE_MODE31`.
- User-visible graphics configuration and early GDS state: `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_SHADER_ARRAY_CONFIG`, `GDS_ATOM_*`, `GDS_CNTL_STATUS`, `GDS_CONFIG`, `GDS_DEBUG_CNTL`, `GDS_DEBUG_DATA`, and the beginning of `GDS_DEBUG_REG0`.

Notable public field contracts visible in this chunk include:

- `GB_ADDR_CONFIG__ROW_SIZE_MASK` / `GB_ADDR_CONFIG__ROW_SIZE__SHIFT` and `GB_ADDR_CONFIG__NUM_SHADER_ENGINES_MASK` / `GB_ADDR_CONFIG__NUM_SHADER_ENGINES__SHIFT`, used by GFX6 initialization to derive tiling configuration from memory and ASIC topology.
- `CP_COHER_CNTL__*` masks for selecting color buffer, depth buffer, texture cache, shader cache, and destination-base coherency actions.
- `DB_DEPTH_CONTROL__*` masks for depth/stencil enable, write enable, comparison functions, and color-write behavior on depth pass/fail.
- Repeated `CB_COLORn_INFO__*` masks for color render-target format, number type, compression, fast clear, endian, blend optimization, and FMASK compression behavior.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- `#ifndef GFX_6_0_SH_MASK_H`
- `#define GFX_6_0_SH_MASK_H`

The visible range does not include the closing `#endif`, so the guard is opened here and closed in a later chunk of the same file.

Runtime control flow is created by includers. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c` includes this header and uses masks/shifts while programming registers. In GFX6 initialization, `gb_addr_config` is cleared with `GB_ADDR_CONFIG__ROW_SIZE_MASK`, populated with values shifted by `GB_ADDR_CONFIG__ROW_SIZE__SHIFT`, then written to several hardware address-configuration registers. This chunk therefore supplies constants that affect register programming flow, but the decisions and register writes live outside the header.

## State Model

The header has no storage state of its own. Its macros describe packed hardware state:

- `*_MASK` constants select bit ranges in 32-bit register values.
- `*__SHIFT` constants define the low bit position used to encode or decode a field.
- Full-width data registers use masks such as `0xffffffffL` with shift `0`.
- Reserved or unused fields are explicitly named in some groups, especially `GDS_ATOM_*` and `GDS_DEBUG_*`, which helps callers preserve or inspect reserved bit ranges.

The state represented by the macros spans multiple GPU hardware blocks:

- Color buffer state for blending, render-target metadata, compression, masks, and performance counters.
- Command processor state for queues, rings, interrupts, DMA, coherency, fences, semaphores, scratch, and counters.
- Depth/stencil state for z/stencil storage, htile, render overrides, shader control, EQAA, and z-pass counters.
- Global memory/tiling state for pipe, bank, row, shader-engine, GPU, tile-mode, sample-split, and pipe-config encodings.
- GDS atomic/debug state for global data-share operations and status bits.

Because these are register encodings, correctness depends on matching the exact GFX6 hardware specification. A wrong mask or shift can silently program the wrong hardware bits.

## Dependencies and Integration

Direct dependencies inside this chunk are minimal:

- The chunk relies only on the C preprocessor and integer literal syntax.
- It has no `#include` directives.
- It uses the Linux/DRM convention of paired generated ASIC register headers: `_d.h` files provide register addresses, while `_sh_mask.h` files provide field masks and shifts.

Observed in-repository includers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c`

The macros must integrate with register names from `gca/gfx_6_0_d.h` and with related block headers under `bif`, `gmc`, `oss`, `dce`, and `smu`. The same macro naming style appears in later generation headers such as `gfx_8_0_sh_mask.h`, so consumers may rely on stable naming patterns across ASIC generations.

## Risks

- Hardware mismatch risk: these constants are low-level hardware ABI. Any incorrect mask/shift can corrupt register programming, cause hangs, break rendering, or misconfigure memory tiling.
- Global macro namespace risk: all exported names are unscoped preprocessor macros. Including multiple ASIC-generation mask headers in one translation unit can create collisions where register names are reused across generations.
- Literal typing risk: many masks use an `L` suffix, including high-bit masks such as `0x80000000L`. On Linux-supported targets this is normally safe, but misuse in signed arithmetic or non-32-bit assumptions could still produce bugs in external consumers.
- Repetition drift risk: many register families are repeated for indices 0-7 or 0-31. Manual edits are error-prone because one inconsistent field in a repeated group may compile cleanly while only affecting a specific render target or tile mode.
- Include-boundary risk: this chunk opens the header guard but does not close it. Partial extraction or malformed chunk merging would produce an unterminated include guard.
- Reserved-field risk: macros named `UNUSED` expose reserved bits. Callers should avoid setting those fields unless hardware documentation requires it.

## Unresolved Cross-Chunk References

- The include guard closure is outside this line range.
- The chunk ends in the middle of the `GDS_DEBUG_REG0` register definition group. Visible fields include `buff_write`, `cstate`, `flush_request`, and `last_pixel_ptr`; remaining `GDS_DEBUG_REG0` fields likely continue in the next chunk.
- Later GDS per-VMID, graphics, shader, SPI, SQ, texture, VGT, and other GFX6 register masks are not visible here and must be researched in later chunks before producing a full-file report.
- Address definitions for these registers are not in this header; they are expected from companion files such as `gca/gfx_6_0_d.h`.
- Semantic meanings of numeric field values, such as blend factors, compare functions, pipe configuration encodings, and tile modes, are not defined here. They may be provided by enum headers such as `gca/gfx_7_2_enum.h`, `si_enums.h`, hardware documentation, or caller-side constants.


### chunk_6f5c46665630_0002 lines 4332-8717

# Chunk Research: chunk_6f5c46665630_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 4332-8717

## Scope

This chunk is a contiguous block of 4,386 preprocessor definitions from an AMD GFX 6.0 register bitfield mask header. Every line in the range is a `#define`; there are no functions, structs, enums, includes, conditionals, or comments in this slice. The exported surface is generated-style C preprocessor constants that pair each hardware register field with a `<REGISTER>__<FIELD>_MASK` value and a matching `<REGISTER>__<FIELD>__SHIFT` value.

The range starts inside the `GDS_DEBUG_REG0` field list and ends inside the `SQ_BUF_RSRC_WORD1` buffer-resource descriptor field list. It covers register-field metadata for GDS, GRBM, IA, PA_CL, PA_SC, PA_SU, RAS, RLC, SCRATCH, SETUP, SPI, and the beginning of SQ buffer resource words.

## APIs Defined In This Chunk

The API is entirely macro-based. Downstream driver code can include this header and use the mask/shift constants to build, update, extract, or decode 32-bit GPU register values. For a field named `FOO__BAR`, the intended access pattern is normally:

- mask with `FOO__BAR_MASK`
- shift by `FOO__BAR__SHIFT`
- combine with register offsets and MMIO helpers declared elsewhere

Major register groups visible in this chunk:

- `GDS_*`: global data share debug/status fields, GWS resource fields, SEC/DED counters, OA DED flags, performance counters, read/write data paths, and write completion fields.
- `GRBM_*`: graphics register bus manager CAM, debug, snapshot readiness, clocking, broadcast/indexing, interrupts, performance counters, read-error reporting, scratch registers, soft reset, status, and idle timing fields.
- `IA_*`: input assembler control/status, debug registers, multi-VGT parameters, performance counters, and VMID override fields.
- `PA_CL_*`: clipper and viewport transform fields, including clip controls, NaN/Inf behavior, user clip planes, viewport scales/offsets for indices 0-15, VS output controls, and VTE controls.
- `PA_SC_*`: scan converter anti-aliasing, sample locations, centroid priority, clip rectangles, edge rules, scissor rectangles, line state, mode controls, raster config, viewport depth limits, window offset, and performance counter fields.
- `PA_SU_*`: setup unit line/point/polygon offset, primitive filter, screen mode, vertex control, debug, and performance counter fields.
- `RAS_*`: signature control, mask, and per-block signature registers for BCI, CB, DB, IA, PA, SC, SPI, SQ, SX, TA, TD, and VGT.
- `RLC_*`: run-list controller power-gating, clock-gating, load balancing, memory controller, SERDES, SMU interaction, status, microcode, and performance monitor fields.
- `SCRATCH_*`: scratch address, scratch registers 0-7, and scratch mask fields.
- `SETUP_DEBUG_REG*`: setup/debug visibility fields.
- `SPI_*`: shader processor interpolator arbitration, barycentric/interpolation controls, debug/busy state, GDS credits, load-balance fields, performance counters, PS input controls, shader program addresses/resources, trap addresses, user data registers, export formats, temporary ring sizing, and slave debug busy fields.
- `SQ_*`: the beginning of shader queue buffer resource descriptor definitions, including `SQ_ALU_CLK_CTRL`, `SQ_BUF_RSRC_WORD0`, and the visible portion of `SQ_BUF_RSRC_WORD1`.

Repeated indexed API families are prominent. Examples include viewport registers for 16 viewport slots, `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, shader user data registers 0-15 for ES/GS/HS/LS/PS/VS stages, and performance counter high/low/select register families.

## Control Flow

There is no runtime control flow in this chunk. The only evaluation model is C preprocessor substitution at compile time.

The implicit data flow is mechanical:

1. A register programming site chooses a hardware register using address definitions from companion headers.
2. It uses one or more `*_MASK` constants from this file to isolate or clear bitfields.
3. It uses the matching `*__SHIFT` constant to align values into or out of those fields.
4. The resulting 32-bit value is passed to register access helpers outside this file.

The chunk itself has no branches, no macro functions, and no conditional compilation. Its ordering follows register namespace order rather than executable order.

## State And Data Effects

This chunk defines no storage and mutates no state directly. The constants describe externally visible GPU register state:

- debug and busy flags report state in GDS, GRBM, IA, PA, setup, SPI, and SPI slave logic;
- control fields configure clipping, viewport transforms, scan conversion, rasterization, shader input interpolation, shader resources, power gating, clock gating, and RLC behavior;
- performance counter fields select and read counter data;
- read/write data path macros describe register fields used by GDS and scratch interfaces;
- RAS signature fields expose hardware signature/checking state.

Correct state interpretation depends on consumers applying the mask and shift together. A mask without its matching shift can produce wrong packed values, and a shift without the correct mask can leak adjacent field bits.

## Dependencies

This chunk depends on the surrounding header for the include guard and license, which appear earlier in the file. It has no local include dependencies in the requested range.

External dependencies are semantic rather than syntactic:

- companion GFX 6.0 register offset headers define the register addresses that correspond to these field masks;
- AMDGPU/DRM register access helpers perform the actual MMIO reads and writes;
- hardware documentation or generated register databases define the authoritative bit layouts;
- C preprocessor users expect hexadecimal constants with an `L` suffix and 32-bit register semantics;
- adjacent chunks complete split register definitions at the beginning and end of this range.

The constants are likely consumed throughout AMD GPU initialization, command processor setup, shader stage programming, power management, debug, performance counter, and error-reporting code, but those consumers are outside this header slice.

## Risks And Invariants

- The macro names encode the register and field identity. Renaming any macro is an API break for all driver code that references the generated name.
- The mask and shift for each field must remain paired. A typo in either value can silently program the wrong hardware bits.
- Many fields are part of repeated register families. Inconsistent values across indexed variants, such as viewport slots, shader user data slots, or PS input controls, can create hard-to-debug per-slot rendering failures.
- Some fields overlap intentionally only through reserved/unused/spare definitions, while functional fields should not overlap within a register. Consumers must treat `UNUSED` and `spare` masks as documentation of reserved areas, not as general-purpose writable bits.
- Several status/debug registers expose busy, ready, error, FIFO, and power-gating state. Misinterpreting active-high bits or clearing fields with a full-register write can affect hardware bring-up and diagnostics.
- RLC, GRBM soft reset/status, power-gating, and clock-gating fields are especially sensitive because they coordinate GPU block availability. Incorrect masks can cause hangs, failed idle waits, or incomplete resets.
- Shader program resource fields define VGPR/SGPR counts, priority, floating-point mode, scratch/trap/user-SGPR enablement, and stream-out behavior. Incorrect packing can produce shader launch failures or wrong rendering.
- The file appears generated. Manual edits risk divergence from the hardware register database and from companion address/header files.

## Unresolved Cross-Chunk References

- The chunk begins after earlier `GDS_DEBUG_REG0` fields. Lines before 4332 define additional fields such as `buff_write`, `cstate`, `flush_request`, and `last_pixel_ptr`, so the complete `GDS_DEBUG_REG0` layout must be read from the previous chunk.
- The chunk ends before `SQ_BUF_RSRC_WORD2` and the remainder of SQ resource descriptor definitions. The complete SQ buffer resource API continues in the next chunk.
- Register address macros are not in this chunk. To map these masks to MMIO addresses, the corresponding GFX 6.0 offset header must be consulted.
- Macro consumers are not visible here. The practical semantics of individual fields, reset requirements, and safe write sequences must be resolved from AMDGPU driver code and hardware documentation.
- The merged per-file report should connect this chunk with the rest of `gfx_6_0_sh_mask.h` to describe the full register namespace coverage and any file-level generation conventions.


### chunk_1d95d98d5a02_0003 lines 8718-12821

# Chunk Research: chunk_1d95d98d5a02_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 8718-12821

## Scope And Role

This chunk is the final large slice of the AMD Southern Islands / GFX 6.0 shader-mask header. It contains C preprocessor definitions only: 4,102 `#define` lines arranged as 2,051 `<REGISTER>__<FIELD>_MASK` macros and 2,051 matching `<REGISTER>__<FIELD>__SHIFT` macros. There are no functions, structs, enums, conditionals, mutable variables, or executable statements.

The API exposed by this slice is bitfield metadata for GFX 6.0 registers and packet/descriptor words. Consumers combine these masks and shifts with register offsets from `gca/gfx_6_0_d.h` and with helpers such as `REG_GET_FIELD()` / `REG_SET_FIELD()` or direct shift/mask expressions. The range starts in the middle of the SQ buffer-resource descriptor definitions, at `SQ_BUF_RSRC_WORD2__NUM_RECORDS_MASK`, and runs through the last visible data macro, `WD_DEBUG_DATA__DATA__SHIFT`, immediately before the file's closing `#endif`.

## APIs And Data Defined

The direct API is generated macro data with the pattern:

- `<REG>__<FIELD>_MASK`: a hexadecimal bit mask, usually with `L` suffix, identifying field bits in a 32-bit register or encoded word.
- `<REG>__<FIELD>__SHIFT`: the bit position used to align field values before insertion or after extraction.

Major visible families:

- `SQ_*` and `SQC_*` at lines 8718-10045 cover shader queue resources, SQC cache/configuration, SQ config/debug/error counters, instruction encodings, interrupt words, local-buffer counters, image/buffer resource descriptors, image sampler descriptors, SQ indexed access fields, performance counters, power throttle fields, instruction-format words, thread trace registers/trace-token words, wave state registers, and TTMP registers.
- `SX_*` and `SXIFCCG_*` at lines 10046-10423 cover shader export/debug busy state, SX interface clock-gating debug registers, and SX performance counters.
- `TA_*`, `TD_*`, `TCP_*`, `TCA_*`, `TCC_*`, and `TCI_*` at lines 10424-10947 cover texture address/data/cache blocks, clock-gating controls, cache addressing and channel steering, invalidation, error-detection counters, FIFO/credit/status fields, and texture/cache performance counters.
- `USER_SQC_BANK_DISABLE` at lines 10948-10955 exposes user SQC bank-disable fields for shader-bank selection by shader type.
- `VGT_*` at lines 10956-12817 covers vertex geometry/tessellation state: cache invalidation, status/debug registers, DMA/index/draw initiator controls, event initiators, FIFO depths, primitive grouping and vector formatting, GS/ES/HS/LS/VS stage controls, ring sizes and offsets, tessellation-factor controls, draw index bounds/counts, streamout configuration and buffer fields, VGT performance counters, and system configuration.
- `WD_DEBUG_DATA` at lines 12818-12819 exposes the whole-word data field for a work-distributor debug-data register.

Representative offset pairings visible in `gfx_6_0_d.h` include `mmSQ_BUF_RSRC_WORD3` at `0x23C3`, `mmSQ_THREAD_TRACE_*` offsets around `0x2380`-`0x23B1`, `mmTCP_ADDR_CONFIG` at `0x2B05`, `mmVGT_GS_MODE` at `0xA290`, and `mmVGT_SHADER_STAGES_EN` at `0xA2D5`. This chunk supplies field layout for those register names, not their addresses.

## Control Flow

There is no runtime control flow in this header chunk. The macros influence driver behavior when C code includes the header and uses the fields to build register values:

1. A Southern Islands consumer includes `gca/gfx_6_0_d.h` for `mm*` offsets and this file for field masks/shifts.
2. Code reads a 32-bit hardware register with a helper such as `RREG32(mmTCP_ADDR_CONFIG)` or takes a literal register-init value from a table.
3. The code extracts or updates a field using `REG_GET_FIELD()`, `REG_SET_FIELD()`, or explicit `(value & MASK) >> SHIFT` / `value << SHIFT` expressions.
4. Writes through `WREG32()`, golden-register application code, command-buffer setup, or power-management paths produce the actual hardware side effects.

An in-tree example is `gfx_v6_0_setup_tcc()` in `amdgpu/gfx_v6_0.c`, which reads `mmTCP_ADDR_CONFIG`, updates the `TCP_ADDR_CONFIG.NUM_TCC_BANKS` field, and writes `mmTCP_CHAN_STEER_HI/LO`. `amdgpu/si.c` also contains golden-register tables using `mmTCP_ADDR_CONFIG`, `mmTCP_CHAN_STEER_*`, `mmSQ_DED_CNT`, `mmSQ_SEC_CNT`, `mmSX_DEBUG_1`, `mmTA_CNTL_AUX`, `mmVGT_FIFO_DEPTHS`, and `mmVGT_GS_VERTEX_REUSE`.

## State And Data Effects

This chunk has no storage and mutates no state by itself. It describes hardware-owned state and packed command/descriptor state:

- Shader descriptors and instruction words: buffer/image/sampler descriptors, LDS/GDS/VMEM/TBUFFER/MIMG/MUBUF/MTBUF encodings, scalar/vector op formats, interpolation, exports, and interrupt payloads.
- Shader diagnostics and profiling: SQ/SQC error counters, DED/SEC metadata, local-buffer counters, 16 SQ performance counters, thread trace setup/status/token fields, wave status/mode/PC/EXEC/M0/TTMP fields, and debug status registers.
- Texture/cache memory path: TA/TD/TCP/TCC/TCA/TCI clocking, cache addressing, channel steering, invalidation, EDC counters, credits/FIFO depths, status, and performance monitors.
- Geometry pipeline: VGT cache invalidation, draw initiation, DMA/index registers, primitive grouping, shader-stage enablement, geometry-shader rings and output types, tessellation parameters, vertex reuse, streamout, performance counters, and extensive VGT debug-register fields.

The most important invariant is that a mask and its matching shift define the same bitfield. Consumers generally assume `(MASK >> SHIFT)` yields the maximum encodable value and that shifted values fit inside `MASK`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_d.h` is the matching address header. This chunk is field layout only; consumers need the `mm*` address constants from that file to access real registers.
- Direct include users visible in this tree are `amdgpu/gfx_v6_0.c`, `amdgpu/si.c`, `amdgpu/dce_v6_0.c`, `pm/legacy-dpm/si_dpm.c`, and `pm/legacy-dpm/si_smc.c`, each including both `gfx_6_0_d.h` and `gfx_6_0_sh_mask.h`.
- Register helper dependencies include `RREG32()`, `WREG32()`, `REG_GET_FIELD()`, `REG_SET_FIELD()`, and golden-register table application code elsewhere in the AMDGPU driver.
- ASIC-family coupling is strict. Similar macro names exist in later `gfx_7_*`, `gfx_8_*`, and `gc_*` headers, but field positions and available fields can differ.
- Some semantic names, especially SQ thread-trace token fields and instruction encodings, depend on enum/value definitions outside this chunk, such as Southern Islands enum headers and hardware documentation.

## Risks And Invariants

- Numeric fidelity is the primary risk. Any wrong mask or shift can silently corrupt hardware register programming, with failures ranging from bad performance-counter readings to invalid shader/geometry/cache configuration.
- Generated name spelling is part of the API. Consumers rely on exact token names, including awkward generated names such as fields ending in `_MASK_MASK` and misspellings such as `UNUNSED`; "cleanup" renames would break builds.
- Many registers have duplicate offsets in `gfx_6_0_d.h` because the same register word is interpreted through multiple packet or token layouts. Duplicate values are not necessarily errors.
- Full-width fields like `*_DATA_MASK 0xffffffffL`, `*_BASE_ADDRESS_MASK`, and whole-counter fields require 32-bit arithmetic expectations. Host type width and signedness should not be changed casually.
- Power, cache, and memory-addressing fields such as `SQ_POWER_THROTTLE*`, `TCP_ADDR_CONFIG`, `TCP_CHAN_STEER_*`, `TA/TD/TCC/TCA` clock-gating controls, and cache invalidation fields are operationally sensitive.
- Debug and trace fields are not harmless metadata. Incorrect `SQ_THREAD_TRACE_*`, `SQ_WAVE_*`, `SX_DEBUG_*`, or `VGT_DEBUG_*` layouts can break diagnostics or expose misleading low-level GPU state.
- VGT shader-stage, GS, tessellation, streamout, and index/draw fields affect command processor and graphics pipeline behavior. Mask drift here can produce rendering errors that are difficult to localize.

## Unresolved Cross-Chunk References

- Lines before 8718 contain the beginning of this header and the start of the `SQ_BUF_RSRC_WORD*` descriptor family, including `SQ_BUF_RSRC_WORD0`, `SQ_BUF_RSRC_WORD1`, and the file's include guard.
- The range begins mid-family at `SQ_BUF_RSRC_WORD2`; callers interpreting a complete buffer resource descriptor need the previous chunk for words 0-1.
- This chunk ends with the file's final data macros and closing `#endif`, but earlier chunks are needed for the full generated header context and all non-SQ/SX/texture/VGT register families.
- Exact register addresses, base selection, and duplicate-address interpretation are not in this chunk; they require `gfx_6_0_d.h`.
- Higher-level enum values for shader stages, primitive types, thread-trace token types, data/number formats, sampler modes, and instruction opcodes are outside this chunk.

