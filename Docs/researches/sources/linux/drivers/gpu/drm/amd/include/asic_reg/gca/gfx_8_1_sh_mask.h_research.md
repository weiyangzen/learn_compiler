# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7d1d7f0dbde6_0001: lines 1-4616
- chunk_4864b6d7db07_0002: lines 4617-9229
- chunk_9c6eaacb02c0_0003: lines 9230-13904
- chunk_da221090cafd_0004: lines 13905-19051
- chunk_8f2f21039fd5_0005: lines 19052-21368

## Synthesized Findings

### chunk_7d1d7f0dbde6_0001 lines 1-4616

# Chunk Research: chunk_7d1d7f0dbde6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`  
Line range: 1-4616

## Scope and Purpose

This chunk is the first 4616 lines of the AMD GFX 8.1 generated register field mask header. It starts with AMD's MIT-style license block, opens the `GFX_8_1_SH_MASK_H` include guard, and defines preprocessor constants for register bit masks and bit shifts. There are no C functions, structs, enums, global objects, or executable statements in this range.

The visible register coverage is split between the color buffer block (`CB_*`) and the command processor / compute queue block (`CP_*`, `CPC_*`, `CPF_*`, `CPG_*`). The range ends exactly after `CP_HQD_HQ_STATUS1__STATUS__SHIFT`; the next register, `CP_HQD_HQ_CONTROL1`, starts after this chunk.

## APIs

The public API is a compile-time macro namespace. Each hardware register field is represented by two constants:

- `<REGISTER>__<FIELD>_MASK`, containing the field's already-positioned bit mask.
- `<REGISTER>__<FIELD>__SHIFT`, containing the right-shift amount for extracting or placing the field.

There are 4591 `#define` directives in this range: the include guard plus 2295 mask/shift pairs. Callers typically use these macros with register values read from MMIO or with register dwords being built for MMIO writes, for example by clearing a field with the mask and shifting a new field value by the shift constant.

Major macro families in this chunk:

- Color blend and render-target state: `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_COLOR_CONTROL`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`.
- Color target descriptors for slots 0-7: `CB_COLORn_BASE`, `PITCH`, `SLICE`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, `CMASK`, `CMASK_SLICE`, `FMASK`, `FMASK_SLICE`, `CLEAR_WORD0/1`, and `DCC_BASE`.
- Color buffer masks and debug/perf state: `CB_TARGET_MASK`, `CB_SHADER_MASK`, `CB_HW_CONTROL`, `CB_DCC_CONFIG`, `CB_PERFCOUNTER*`, `CB_CGTT_SCLK_CTRL`, and `CB_DEBUG_BUS_1` through `CB_DEBUG_BUS_22`.
- CP deferred/data-fill and ring setup: `CP_DFY_*`, `CP_RB*_*`, `CP_RB_CNTL`, ring read/write pointer address fields, doorbell range/control fields, and write-pointer polling control.
- CP/CPC/CPF interrupt enable/status/debug registers: `CP_INT_CNTL*`, `CP_INT_STATUS*`, `CPC_INT_CNTL`, `CPC_INT_STATUS`, and per-ME/per-pipe interrupt registers.
- Microcode and engine control registers: `CP_PFP_UCODE_*`, `CP_CE_UCODE_*`, `CP_MEC_ME*_UCODE_*`, `CP_ME_CNTL`, `CP_MEC_CNTL`, clock-gating controls, memory sleep controls, and power controls.
- Queue, context, and VMID state: `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_VMID_*`, `CP_PQ_STATUS`, `CP_HPD_*`, `CP_MQD_*`, and `CP_HQD_*` queue descriptor fields visible up to `CP_HQD_HQ_STATUS1`.
- CP cache/coherency, EOP, streamout, append/atomic, DMA, scratch, and statistics registers: `CP_COHER_*`, `COHER_DEST_BASE_*`, `CP_EOP_*`, primitive/invocation counters, `SCRATCH_*`, `CP_APPEND_*`, `CP_*ATOMIC*`, `CP_DMA_*`, `CP_STALLED_STAT*`, `CP_BUSY_STAT`, and `CP_STAT`.

## Control Flow

This header has no runtime control flow. The only control construct in the chunk is the include guard:

- `#ifndef GFX_8_1_SH_MASK_H`
- `#define GFX_8_1_SH_MASK_H`

The matching `#endif` is outside this chunk because the file continues to line 21368. All other lines in this range are unconditional macro definitions. Any runtime behavior comes from external driver code that includes or otherwise consumes these generated constants while programming GFX 8.1 registers.

## State and Data Model

The chunk does not allocate or mutate software state. It models hardware state as bit layouts for 32-bit register dwords:

- Full-width fields use mask `0xffffffff` and shift `0x0`, meaning the register value is treated as a single raw field.
- Address fields are often split between low and high registers, with low bits masked off when hardware requires alignment, such as `..._ADDR_LO` masks starting at bit 2 or bit 5.
- Repeated color target slots 0-7 share mostly identical layouts for base, pitch, slice, view, info, DCC, CMASK, FMASK, clear color, and metadata base registers.
- Repeated CP ring and pipe definitions represent multiple graphics rings, MEC engines, pipes, interrupt blocks, and queue descriptors. Many fields are replicated across `RING0/1/2`, `ME1/ME2`, and `PIPE0` through `PIPE3`.
- Queue state fields encode VMID, queue size, read/write pointer behavior, doorbell offsets, ATC/cache policy/MTYPE memory attributes, privilege/KMD queue flags, IB state, persistent state, quantum scheduling, and HQ status.
- Coherency and synchronization fields encode cache action enables, destination-base enables, coherent range base/size, wait/signal semaphore addresses, timeout controls, and EOP writeback/data behavior.
- Debug and status fields expose busy/stalled sub-block state across CB, CP, CPC, CPF, CPG, HPD, HQD, and scheduler paths.

Because the macros are independent constants, the compiler does not know which masks belong to which register address, when a field is read-only or write-only, or which combinations are legal for a specific ASIC stepping.

## Dependencies

Direct dependencies are minimal:

- The C preprocessor is the only required language feature.
- This header includes no other files and references no external types, functions, variables, or macros.

Practical use depends on adjacent generated register metadata:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h` supplies the corresponding GFX 8.1 register addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h` supplies related enumerated field values where available.
- Neighboring generation headers such as `gfx_8_0_sh_mask.h` and later `gc/*_sh_mask.h` provide similar but not necessarily identical layouts for other ASIC families.

Repository-wide consumers usually combine address macros, mask/shift macros, and register access helpers in AMDGPU or AMDKFD code. This exact header is not directly included by a visible source file in the current tree search, but the macro names and layouts are part of the generated AMD ASIC register interface used by generation-specific driver code and queue-management code.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants encode register layouts directly; an incorrect mask or shift can silently program the wrong hardware bits, leading to failed initialization, corrupted render target state, broken queue scheduling, hangs, missed interrupts, or invalid cache/coherency behavior.

The macro namespace is flat and textual. There is no type checking that prevents a caller from combining a field mask from one register with an address for another register, or from using a GFX 8.1 field layout on another generation whose register changed shape.

Several fields control memory routing or privilege-sensitive state, including VMID, ATC, cache policy, MTYPE, KMD queue, privilege state, doorbell offsets, coherent ranges, semaphore addresses, and EOP writeback addresses. Misprogramming these can affect isolation, memory visibility, or command processor liveness.

The repeated per-slot/per-pipe macros invite copy/paste errors. `CB_COLORn_*`, `CP_RB*_*`, `CP_ME*_PIPE*_*`, and `CP_HQD_*` names differ only by small numeric or engine identifiers, but their fields can be consumed in very different setup flows.

Some fields are visibly marked obsolete or reserved, such as `OBSOLETE`, `RSV_*`, and `RSVR_*` fields. Their presence documents the bit positions, but it does not imply those fields are safe for new writes.

The constants are untyped integer literals. Values such as `0x80000000` may participate in C integer promotion rules before being assigned to an unsigned register dword, so callers should use the surrounding driver patterns for `u32` register values and avoid signed arithmetic surprises.

## Unresolved Cross-Chunk References

- The include guard closes after this range, so this chunk is not a complete standalone header.
- The `CP_HQD_*` queue descriptor section continues immediately after the chunk with `CP_HQD_HQ_CONTROL1`, EOP base/control registers, IB/EOP scheduler state, dequeue/active status, context-save/restore, and other queue management fields.
- Later chunks define the rest of the GFX 8.1 register field namespace, including additional CP/HQD/MQD fields and other graphics blocks not visible in lines 1-4616.
- Address definitions are not in this file; mapping these masks to actual MMIO offsets requires `gfx_8_1_d.h` or generated include paths that pair address and mask headers.
- Field value meanings are only partially inferable from names. Legal enum values, reset values, access permissions, and sequencing requirements are outside this chunk and must be resolved from enum headers, ASIC docs, or the driver code that programs these registers.


### chunk_4864b6d7db07_0002 lines 4617-9229

# Chunk Research: chunk_4864b6d7db07_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 4617-9229

## Scope

This chunk is a middle slice of the generated GFX 8.1 register field mask/shift header. It contains 4,613 visible `#define` lines, all following the generated convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

The range is data-only preprocessor content. It defines no functions, structs, enums, inline helpers, includes, or executable C statements. The first visible register is `CP_HQD_HQ_CONTROL1`, immediately after `CP_HQD_HQ_STATUS1` from the previous chunk. The last visible line is `RLC_ROM_CNTL__EFUSE_DISTRIB_EN_MASK`, so the corresponding shift and the rest of `RLC_ROM_CNTL` continue in the next chunk.

Major register families visible in this chunk include CP HQD queue state, depth buffer (`DB_*`) state, render backend and graphics block (`CC_*`, `GC_USER_*`, `GB_*`) tiling and EDC state, RAS signatures, GRBM status/debug/perf counters, PA clip/setup/scissor/rasterization state, clipper and setup debug state, compute dispatch/program state, CSPRIV tracing, and the beginning of RLC control/perf/debug/BIST/ROM state.

## APIs And Data Defined

The public API surface is the macro set itself. Driver code can include this header and use the symbolic masks and shifts to pack, unpack, update, or test bitfields in MMIO register values. This header supplies field layout only; it does not supply register offsets.

Notable visible API groups:

- `CP_HQD_*`: HQD EOP base/control/read/write pointers, context-save base/control/size, control-stack and wavefront-state offsets, GDS resource state, HQD error fields, and EOP completion counters.
- `DB_*`: depth/stencil buffer base addresses, depth/stencil surface layout, render/depth/stencil control, clear values, HTILE data/surface/preload controls, EQAA/sample-related fields, shader/depth interaction control, counters, debug registers, credits, watermarks, FIFO depths, clock-gating controls, zpass/occlusion counts, and DB perf counters.
- `CC_RB_*`, `GC_USER_RB_*`, `GB_*`: render-backend redundancy/disable maps, graphics address configuration, backend maps, tile-mode entries `GB_TILE_MODE0` through `GB_TILE_MODE31`, macrotile-mode entries `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`, EDC mode/config, and RAS signature registers.
- `GRBM_*`: CAM mapping, GRBM control/power/status, per-shader-engine status, soft reset, debug select/data/snapshot, gfx indexing and broadcast-write selection, read/write error attribution, interrupt/trap controls, DSM bypass, GRBM/global/per-SE perf counter selects and values, scratch registers, and `GRBM_NOWHERE`.
- `PA_CL_*`: viewport transform scale/offset registers for viewports 0-15, VTE control, VS output control, NaN/Inf handling, clip control, guardband adjustment, six user clip planes, point parameters, clip enhancement, and clip reset debug.
- `PA_SU_*`: setup/raster primitive state including vertex quantization, point/line size, line stipple, primitive filter, culling/polygon mode, polygon offset, screen offset, setup perf counters, and SU debug select/data.
- `PA_SC_*`: AA config/masks/sample locations, centroid priority, clip rectangles, edge rules, line controls, raster config, generic/screen/window/viewport scissor rectangles, viewport Z min/max, SC enhancement/DSM/FIFO state, screen extents, SC perf counters, trap-screen registers, and SC debug select/data.
- `CLIPPER_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, `SETUP_DEBUG_REG*`: low-level debug bus fields exposing FIFO fullness/emptiness, valid bits, state-machine state, vertex-store indices, clip codes, event flags, and setup/clipper internal state.
- `COMPUTE_*`: dispatch initiator, dimensions, starts, thread counts, pipeline/perf count enables, program/TBA/TMA addresses, compute program resources, VMID, resource limits, static CU masks per shader engine, temporary ring size, restart coordinates, thread trace, dispatch/threadgroup IDs, relaunch payload, wave restore control/address, and 16 compute user-data registers.
- `CSPRIV_*`: compute private queue connection fields and thread-trace threadgroup/event fields.
- `RLC_*`, `SMU_RLC_RESPONSE`, `GPU_BIST_CONTROL`: RLC control/debug/memory-controller/safe-mode/sleep/status/perf/load-balance/GPM ucode fields, SMU response field, GPU BIST control, and the start of `RLC_ROM_CNTL`.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence later control flow indirectly through register programming helpers that compose values like:

1. Read or initialize a 32-bit register value.
2. Clear a field with `<REGISTER>__<FIELD>_MASK`.
3. Insert a shifted field value using `<REGISTER>__<FIELD>__SHIFT`.
4. Write the composed value to an MMIO offset from the matching GFX 8.1 offset header.

Any branch, wait loop, reset path, queue setup path, compute dispatch setup, or debug/perf collection path that tests or writes one of these fields depends on the masks and shifts being correct. Status fields such as `GRBM_STATUS__GUI_ACTIVE`, `GRBM_STATUS2__RLC_BUSY`, `DB_*_BUSY/CLEAN`, `RLC_STAT__RLC_BUSY`, and HQD pointer/error fields are particularly likely to feed polling and recovery flows outside this header.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. It defines compile-time constants that describe hardware register state layout.

State affected by consumers includes:

- Compute queue and HQD EOP/context-save state.
- Depth/stencil surfaces, HTILE compression metadata, clears, depth/stencil tests, EQAA/MSAA behavior, depth bounds, counters, and DB debug/perf state.
- Tile/macro-tile layout and graphics backend mapping, which are shared assumptions for memory addressing and render-backend routing.
- GRBM global and per-shader-engine busy/clean/error/interrupt/debug/perf state.
- Viewport transform, clipping, culling, setup, rasterization, scissor, AA sample location, centroid, line, and polygon-offset state.
- Low-level clipper/setup/SX debug visibility into internal FIFOs and state machines.
- Compute dispatch dimensions, program address/resource descriptors, CU masks, VMID, user SGPR data, tracing, relaunch, and wave restore state.
- RLC control, safe-mode handshakes, memory-controller transaction attributes, sleep/clock/perf/load-balance/debug/ucode/BIST/ROM controls.

## Dependencies

- This header is the field-layout companion to the GFX 8.1 offset header under the same ASIC register tree. Consumers need both an offset macro and these mask/shift macros to address and modify fields safely.
- Generated AMD GPU register access code typically uses token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or local equivalents that expect exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` names.
- The register semantics depend on the GFX 8.1 hardware specification or generated register database. This file preserves the numeric contract but does not explain enumerated field values.
- CP/KFD/HQD setup paths, amdgpu GFX initialization, reset/idling code, perf counter code, debugfs/register dump code, compute dispatch setup, RLC firmware/control paths, and graphics pipeline state setup may all reference this macro surface.
- Neighbor chunks define adjacent fields for registers split by the requested boundaries: preceding CP MQD/HQD fields before line 4617 and the remainder of `RLC_ROM_CNTL` and later RLC state after line 9229.

## Risks And Invariants

- The critical invariant is exact mask/shift pairing. A wrong mask, wrong shift, or mismatched field name can compile cleanly but pack a value into the wrong hardware bits.
- Many values use full-width masks such as `0xffffffff`; consumers must still use the matching shift and register offset rather than assuming all full-width `DATA`, `COUNT`, or address fields have identical semantics.
- Several generated names contain doubled `MASK` tokens, for example fields ending in `_MASK_MASK`. These are not typos in this file's naming scheme; token-pasting consumers may rely on the exact generated names.
- Repeated instance arrays must remain regular: `GB_TILE_MODE0..31`, `GB_MACROTILE_MODE0..15`, viewport/scissor/Z arrays for 0-15, AA sample-location grids, per-SE GRBM status/perf selectors, and compute user data 0-15. A copy/paste error in one instance could redirect only that hardware lane or viewport.
- Status/debug/perf fields often expose live hardware state. Incorrect masks in `GRBM_STATUS*`, `DB_DEBUG*`, `CLIPPER_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, or `RLC_STAT` could make diagnostics or idle waits misleading.
- Reset and safe-mode fields (`GRBM_SOFT_RESET`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`) are high risk because a single-bit mistake can affect recovery or firmware handshakes.
- Address and memory attributes in HQD, DB surface bases, compute program/TBA/TMA/wave restore, and RLC memory-controller controls should be treated as hardware ABI fields. Mask changes can cause invalid memory addressing, coherency problems, or security/isolation issues.
- The requested chunk is not a standalone syntactic or semantic unit. It starts after `CP_HQD_HQ_STATUS1` and ends mid-`RLC_ROM_CNTL`, so validators must allow boundary-split registers.

## Unresolved Cross-Chunk References

- Lines before 4617 contain `CP_MQD_CONTROL` and `CP_HQD_HQ_STATUS1`; these establish adjacent CP/HQD context but are outside this chunk.
- The shift for `RLC_ROM_CNTL__EFUSE_DISTRIB_EN_MASK` and the remaining `RLC_ROM_CNTL` fields begin after line 9229.
- The matching offset definitions for all visible registers are outside this file and are required to map these masks to actual MMIO addresses.
- Enumerated meanings for fields such as tile modes, array modes, cache policies, memory types, compare functions, stencil ops, reset commands, safe-mode messages, and perf selector IDs are not defined in this chunk.
- Runtime users of these fields are outside the chunk, so this report cannot confirm which fields are actively used by the local driver, firmware loading, KFD queue setup, debug/perf tooling, or recovery paths.


### chunk_9c6eaacb02c0_0003 lines 9230-13904

# Chunk Research: chunk_9c6eaacb02c0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 9230-13904

## Scope

This chunk is a middle slice of the generated AMD GCA/GFX 8.1 register bitfield mask header. It contains preprocessor definitions for hardware register fields, where each field is represented by a `*_MASK` constant and a matching `*__SHIFT` constant. The range is data-only C preprocessor content: it has no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries.

The chunk starts inside the `RLC_ROM_CNTL` field list at `RLC_ROM_CNTL__EFUSE_DISTRIB_EN__SHIFT`, so the corresponding mask and earlier `RLC_ROM_CNTL` fields are in the previous chunk. It ends inside `SQC_DSM_CNTL` after `SQC_DSM_CNTL__SEL_DATA_ICACHE_BANKD__SHIFT`, so later SQC DSM fields and the remainder of the header are in the next chunk.

## APIs And Data Defined

- The public API surface is 4,675 `#define` lines: 2,337 mask constants and 2,338 shift constants across 592 visible register names. The one-extra shift is caused by the chunk opening after a mask from the previous chunk.
- Macro names follow the generated convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Consumers combine these with register offsets from the matching `gfx_8_1_d.h` header and AMDGPU MMIO helpers.
- Many full-register fields use `0xffffffff` masks with shift `0`, including counter, data, address, user-data, program-base, and response registers.
- Reserved or unused fields are explicitly represented, so downstream read-modify-write code can preserve or avoid bits that are not part of the documented field interface.

Major visible register families include:

- RLC power, clock, firmware, and general-purpose management: `RLC_GPM_STAT`, `RLC_PG_CNTL`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, dynamic/static CU power-gating masks, load-balancing masks, RLC thread controls, VMID/thread mappings, SERDES read/write controls, scratch/general registers, SRM commands/status, CP response and scheduler fields, SMU command/message/argument fields, SPM ring and sample-delay controls, and GPU IOV fields.
- SPI pixel-shader input interpolation and attribute control: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, barycentric/interpolation controls, shader color/position/Z format fields, and PS/VS output controls.
- SPI debug, trap, performance, queue, and resource controls: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, trap screen base/mask registers, reset/debug/busy fields, compute queue reset/context-save fields, per-CU reserve and reserve-enable fields, perfcounter select/counter/bin fields, wave lifetime limit/status fields, and CS queue active counters.
- CGTS/CGTT clock-gating and per-CU block controls: state-machine controls, readback selectors, TCC disable masks, `CGTS_CU0_*` through `CGTS_CU15_*` fields for SP0/SP1, LDS/SQ, TD/TCP, TA or TA/SQC controls, plus SPI/PC/BCI clock-control override and hysteresis fields.
- Shader program state for PS, VS, GS, ES, HS, and LS stages: TBA/TMA/program base low/high fields, `SPI_SHADER_PGM_RSRC1_*`, `SPI_SHADER_PGM_RSRC2_*`, `SPI_SHADER_PGM_RSRC3_*`, and `SPI_SHADER_USER_DATA_*_0` through `_15`.
- SQ/SQC control fields at the end of the chunk: `SQ_CONFIG`, `SQC_CONFIG`, `SQC_CACHES`, `SQC_WRITEBACK`, and the start of `SQC_DSM_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The control effect is indirect: C code includes the header and uses these constants to compose bitfield values for MMIO reads, writes, and read-modify-write updates.

Typical consuming flow is:

1. GFX 8.x driver code includes a GCA register offset header and a matching shift/mask header.
2. Code reads or prepares a 32-bit register value through `RREG32`, `WREG32`, or helper macros/functions that build field values from `FIELD__SHIFT` and `FIELD_MASK`.
3. The mask selects the hardware field bits, and the shift positions the logical value into or out of that field.
4. The resulting value programs RLC power management, shader setup, clock gating, debug/trap state, performance counters, or cache/SQ behavior.

Visible direct consumer examples in this tree include `gfx_v8_0.c` polling `RLC_GPM_STAT__GFX_CLOCK_STATUS_MASK` and `RLC_GPM_STAT__GFX_POWER_STATUS_MASK` during GFX power-gating state transitions. This exact `gfx_8_1_sh_mask.h` file was not directly included by the sampled `gfx_v8_0.c`; instead that file includes `gfx_8_0_sh_mask.h`, which contains closely related macro names. GFX 8.1 consumers may be generated, conditionally included elsewhere, or absent from this reduced tree.

## State And Data Effects

- The chunk has no mutable software state and performs no IO by itself.
- Its constants define the bit-level contract for MMIO register state in GFX 8.1 hardware.
- State affected by consumers includes RLC firmware and power-gating state, CU power masks, RLC/SMU and RLC/CP mailboxes, SPM performance monitoring buffers, shader stage program resources, user SGPR data registers, trap/debug handling, per-CU resource reservation, wave lifetime counters, SPI/SQ/SQC cache and debug controls, and clock-gating override/hysteresis state.
- `*_MASK` values are the legal bit windows for fields; `*__SHIFT` values are the extraction/insertion offsets. These two definitions are inseparable for correct field packing.
- For 64-bit or address-like register pairs, such as low/high program bases and TBA/TMA registers, this chunk supplies the field widths but not the sequencing rules or address alignment requirements used by callers.

## Dependencies

- The matching offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h`; this chunk only defines fields, not register addresses.
- Neighbor GFX headers such as `gfx_8_0_sh_mask.h` and later `gc_*_sh_mask.h` define similar fields for related ASIC generations. Consumers must include the correct ASIC version because bit layouts can differ subtly even when names match.
- AMDGPU register access depends on driver helpers and macros such as `RREG32`, `WREG32`, field-setting macros, and read-modify-write helpers in the surrounding AMDGPU code.
- Correct use depends on generated register offsets (`mm...` constants), ASIC feature detection, firmware state for RLC/SMU flows, and hardware sequencing rules outside this header.
- The chunk's macro API is compile-time only; there are no type checks, range checks, or value validators attached to these bitfield definitions.

## Risks And Invariants

- The primary invariant is exact generated bitfield fidelity. Changing a mask or shift can silently program the wrong hardware bits while still compiling.
- Mask/shift pairs must stay synchronized. A correct mask with the wrong shift, or the reverse, corrupts field packing and extraction.
- Reserved and unused masks should not be treated as permission to write arbitrary values; they document bit coverage but callers generally need to preserve reset or hardware-owned values.
- Repeated per-CU and per-shader-stage blocks have highly regular names and layouts. Copy/paste or generator drift in one indexed instance, such as `CGTS_CU<n>_*`, can break only one CU path and be hard to detect from compilation.
- Some fields have names like `TYPE_MASK_MASK`, `QUEUE_MASK_MASK`, and `CU_MASK_MASK` because the hardware field name itself includes `MASK`. These are intentional generated names, not duplicate suffix errors.
- The chunk begins and ends mid-register. Chunk-local pair checks will report incomplete field groups for `RLC_ROM_CNTL` at the start and `SQC_DSM_CNTL` at the end unless cross-chunk continuation is considered.
- The file is not self-sufficient for address computation. Using these constants with the wrong offset header or ASIC generation can target valid-looking but incorrect register fields.
- Direct inclusion appears limited or absent in the sampled source tree; stale generated definitions may remain compile-clean until a platform-specific path includes them.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `RLC_ROM_CNTL`, including the mask for `EFUSE_DISTRIB_EN` and earlier fields.
- The next chunk contains the rest of `SQC_DSM_CNTL` and later SQ/SQC or trailing register-field definitions, plus the eventual header close.
- Register offsets and base addressing are outside this chunk in the matching GFX 8.1 offset header.
- The actual programming sequences for RLC power gating, SPM setup, shader stage programming, trap/debug handling, clock gating, and cache control are outside this header in AMDGPU implementation files and firmware interactions.
- The authoritative generator/source database for these bit layouts is not visible here, so reserved-field intent, legal field value ranges, and hardware sequencing constraints cannot be fully verified from this chunk alone.


### chunk_da221090cafd_0004 lines 13905-19051

# Chunk Research: chunk_da221090cafd_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 13905-19051

## Scope and Role

This chunk is a generated-style AMD GFX 8.1 graphics-core register bitfield header segment. It contains only C preprocessor constants: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` definitions for shader queues, shader resource descriptors, thread-trace packet decoding, shader instruction formats, texture/cache blocks, global data share state, vertex geometry/tessellation front-end state, and work distributor debug state.

The chunk starts in the middle of `SQC_DSM_CNTL`, after the instruction-cache bank A-C fields from the previous chunk, and ends in the middle of `WD_DEBUG_REG7`. It does not define register addresses or executable behavior. Its role is to provide stable bit positions and masks used by AMDGPU code when composing, updating, or decoding 32-bit MMIO register values and hardware packet words for the GFX 8.1 ASIC family.

## Visible API Surface

- `SQC_DSM_CNTL`, `SQ_DSM_CNTL`, `TCC_DSM_CNTL`, `TD_DSM_CNTL`, `TCP_GATCL1_DSM_CNTL`, `TCP_DSM_CNTL`, and `GDS_DSM_CNTL` expose DSM/stress-test style selector and single-write controls for instruction cache, data cache, SGPR, LDS, SP, TCC, TD, TCP, and GDS subblocks.
- `SQ_RANDOM_WAVE_PRI`, `SQ_REG_CREDITS`, and `SQ_FIFO_SIZES` describe shader-queue scheduling priority/randomization, SRBM/command credit accounting, busy/overflow status, and FIFO sizing fields.
- `CC_GC_SHADER_RATE_CONFIG` and `GC_USER_SHADER_RATE_CONFIG` expose double-precision rate, SQC balance disable, and half-LDS controls from privileged and user-facing shader-rate configuration registers.
- `SQ_INTERRUPT_AUTO_MASK`, `SQ_INTERRUPT_MSG_CTRL`, `SQ_INTERRUPT_WORD_CMN`, `SQ_INTERRUPT_WORD_AUTO`, and `SQ_INTERRUPT_WORD_WAVE` define interrupt mask, stall, auto/wave interrupt packet, context-id, shader-engine/shader-array, CU, SIMD, wave-id, and timestamp bitfields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`, `SQ_PERFCOUNTER0-15_LO`, `SQ_PERFCOUNTER0-15_HI`, and `SQ_PERFCOUNTER0-15_SELECT` define shader-stage enable bits, counter rate/flush behavior, shader-array masks, force enable, 64-bit counter storage, perf event selection, SQC bank/client masks, SPM mode, SIMD mask, and perf mode.
- `CC_SQC_BANK_DISABLE` and `USER_SQC_BANK_DISABLE` provide per-SQC bank-disable masks for four SQC instances.
- `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `CGTT_SX_CLK_CTRL0-4`, `TCC_CGTT_SCLK_CTRL`, `TCA_CGTT_SCLK_CTRL`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCP_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, and `CGTT_WD_CLK_CTRL` expose clock-gating delay, hysteresis, disable, override, and reserved fields for many graphics subblocks.
- `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `SQ_TIME_HI`, and `SQ_TIME_LO` define shader power throttling, min/max power level controls, and 64-bit time split fields.
- `SQ_THREAD_TRACE_BASE`, `BASE2`, `SIZE`, `MASK`, `USERDATA_0-3`, `MODE`, `CTRL`, `TOKEN_MASK`, `TOKEN_MASK2`, `PERF_MASK`, `WPTR`, `STATUS`, `CNTR`, and `HIWATER` describe thread-trace buffer setup, token filtering, stall/drop behavior, shader-engine targeting, wrap/interrupt behavior, write pointer, busy/full status, counters, and high-water mark.
- `SQ_THREAD_TRACE_WORD_*` definitions decode emitted trace packet words, including common token type/timestamp fields, instruction PC/userdata/timestamp splits, wave-start metadata, register events, CS register events, event tokens, issue tokens, and perf counter token payloads.
- `SQ_LB_CTR_CTRL` and `SQ_LB_DATA_*` expose lightweight counter control and 32-bit ALU/TEX cycle and stall data fields.
- `SQC_EDC_CNT`, `SQ_EDC_SEC_CNT`, `SQ_EDC_DED_CNT`, `SQ_EDC_INFO`, `TCC_EDC_CNT`, `TCP_EDC_CNT`, `TCP_ATC_EDC_GATCL1_CNT`, `SQC_ATC_EDC_GATCL1_CNT`, `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, and `GDS_EDC_OA_DED` define correctable/double-error counters and source-identifying fields for shader, cache, ATC/GATCL1, and GDS error reporting.
- `SQ_BUF_RSRC_WORD0-3`, `SQ_IMG_RSRC_WORD0-7`, `SQ_IMG_SAMP_WORD0-3`, `SQ_FLAT_SCRATCH_WORD0-1`, `SQ_M0_GPR_IDX_WORD`, `SH_MEM_BASES`, `SH_MEM_APE1_BASE`, `SH_MEM_APE1_LIMIT`, `SH_MEM_CONFIG`, `SH_HIDDEN_PRIVATE_BASE_VMID`, and `SH_STATIC_MEM_CONFIG` describe shader-visible resource descriptor, sampler, scratch, memory aperture, private base VMID, and memory configuration bit layouts.
- `SQ_IND_INDEX`, `SQ_CMD`, `SQ_IND_DATA`, `SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_HV_VMID_CTRL`, `SQ_WREXEC_EXEC_LO`, and `SQ_WREXEC_EXEC_HI` provide indirect debug/register access, command, timestamp, hypervisor VMID, and wave execution write masks.
- `SQ_WAVE_*` registers expose wave instruction, PC, issue-buffer debug, exec mask, status, mode, trap status, hardware id, GPR/LDS allocation, M0, trap base/memory address, and TTMP0-11 fields.
- `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SQ_DEBUG_STS_GLOBAL3`, `SQ_DEBUG_STS_LOCAL`, and `SQ_DEBUG_CTRL_LOCAL` define global/local shader debug busy, wave-stall, VMID, and trap-mask status/control fields.
- `SQ_SOP2`, `SQ_VOP1`, `SQ_MTBUF_1`, `SQ_EXP_1`, `SQ_MUBUF_1`, `SQ_SMEM_1`, `SQ_INST`, `SQ_EXP_0`, `SQ_MUBUF_0`, `SQ_VOP_SDWA`, `SQ_VOP3_0`, `SQ_VOP2`, `SQ_MTBUF_0`, `SQ_SOPP`, `SQ_FLAT_0`, `SQ_VOP3_0_SDST_ENC`, `SQ_MIMG_1`, `SQ_SOP1`, `SQ_SOPC`, `SQ_FLAT_1`, `SQ_DS_1`, `SQ_VOP3_1`, `SQ_SMEM_0`, `SQ_MIMG_0`, `SQ_SOPK`, `SQ_DS_0`, `SQ_VOP_DPP`, `SQ_VOPC`, and `SQ_VINTRP` define instruction encoding masks for scalar, vector, buffer, image, export, flat, LDS/data-share, DPP, and interpolation instruction formats.
- `SX_DEBUG_BUSY*`, `SX_DEBUG_1`, `SX_PERFCOUNTER*`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0-7_BLEND_OPT` cover shader export debug busy state, perf counters, pixel-shader down-conversion, blend epsilon, blend optimization control, and per-MRT optimization fields.
- `TCC_*`, `TCA_*`, `TA_*`, `TD_*`, `TCP_*`, `TC_CFG_*`, `TCI_*`, and `TCP_WATCH*` define texture cache controller/arbiter, texture address/data, TCP invalidation/status/control, channel steering, address config, credits, perf counters, buffer hashing, load/store/atomic/volatile policies, watchpoint addresses/control, and cache-interface control/status fields.
- `GDS_*` definitions cover GDS configuration, status, protection faults, VM faults, debug registers, read/write and burst data paths, atomics, global wave sync resources, ordered append counters/address/incdec/ring size, perf counters, per-VMID base/size/GWS/OA allocation, GWS reset masks, OA reset controls, context-switch counters, and CGPG restore state.
- `CS_COPY_STATE` and `GFX_COPY_STATE` expose graphics/compute copy-state fields.
- `VGT_*`, `IA_*`, `CC_GC_SHADER_ARRAY_CONFIG`, `GC_USER_SHADER_ARRAY_CONFIG`, and `GFX_PIPE_CONTROL` define input assembler, DMA/index/draw initiation, primitive type/count, vertex bounds, reuse/deallocation, tessellation, geometry-shader mode and ring sizing, streamout, shader-stage enable, LDS/HS configuration, multi-VGT parameters, pipe control, and front-end debug/status fields.
- `WD_CNTL_STATUS`, `WD_ENHANCE`, `WD_DEBUG_CNTL`, `WD_DEBUG_DATA`, `WD_QOS`, `CC_GC_PRIM_CONFIG`, `GC_USER_PRIM_CONFIG`, and `WD_DEBUG_REG0-7` describe work distributor status, enhanced mode, debug mux/data, draw stall, primitive config, FIFO/status, DMA/draw pipeline, IA/IA1 handshake, dual-IA mode, and shader-engine arbiter debug fields.

## Control Flow

There is no C runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants.

The implied access pattern is:

1. Select a register address from a companion GFX 8.1 offset/header file.
2. Compose, mask, or decode a field value using `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Read, write, or update the hardware register through AMDGPU register helpers, debugfs/perf paths, GPU initialization code, command submission support, or diagnostics code outside this chunk.

The only sequencing visible here is hardware-protocol sequencing implied by field names. Examples include thread-trace setup before enabling capture, cache invalidate/writeback before checking completion, perf counter select/control before reading low/high values, GDS read/write/burst/atomic address and data pairings, and VGT/IA/WD front-end programming before draw dispatch.

## State Model

- All state described here is hardware register state or hardware packet-word layout, not C-owned memory.
- Most fields are 32-bit MMIO bitfields. Full-width masks appear for raw data/counter/payload registers such as counter low/high words, resource base addresses, trace payload data, GDS read/write data, streamout sizes/offsets, and debug data.
- Repeated indexed hardware is represented by repeated macro families:
  - `SQ_PERFCOUNTER0-15` counters and selectors.
  - `SQ_THREAD_TRACE_USERDATA_0-3` and many two-word trace token definitions.
  - `SQ_WAVE_TTMP0-11`.
  - `SX_PERFCOUNTER0-3`, `TCC/TCA/TCP/GDS_PERFCOUNTER0-3`, and corresponding select/select1/lo/hi registers.
  - `TCP_WATCH0-3` watchpoints.
  - `GDS_VMID0-15_BASE`, `GDS_VMID0-15_SIZE`, `GDS_GWS_VMID0-15`, and `GDS_OA_VMID0-15`.
  - `GDS_PS0-7_CTXSW_CNT0-3` per pixel-shader context-switch counters.
  - `VGT_STRMOUT_BUFFER_*_0-3`, `VGT_GSVS_RING_OFFSET_1-3`, and `VGT_GS_VERT_ITEMSIZE(_1-3)`.
  - `WD_DEBUG_REG0-7` debug/state snapshots, with the final register continuing outside the chunk.
- Naming follows the generated convention consistently, including repeated words such as `MASK_MASK` for fields whose hardware field name is itself `MASK`.
- Several registers expose `RESERVED`, `UNUSED`, `SPARE`, or numbered spare fields. These still have masks and shifts, but consumers should preserve them unless hardware documentation explicitly says otherwise.
- Many fields encode queue, VMID, ME, pipe, shader-engine, shader-array, CU, SIMD, wave, ring, and resource indices. These fields tie register state directly to the GPU execution and scheduling model.

## Dependencies and Integration Points

- This header depends on companion register offset/address headers for GFX 8.1. The visible chunk only supplies masks and shifts.
- AMDGPU register helper macros/functions outside this chunk are expected to use these constants for field packing and unpacking.
- SQ/SQC macros integrate with shader setup, debugging, wave inspection, cache maintenance, EDC reporting, performance monitoring, and RLC/firmware diagnostic paths.
- Thread-trace control and packet-word macros integrate with GPU profiling and trace decoders. The `SQ_THREAD_TRACE_WORD_*` definitions are as much a data format contract as an MMIO register contract.
- Instruction-encoding macros integrate with diagnostic decode paths or tools that need to parse raw GCN instruction words.
- SX, TCC, TCA, TA, TD, TCP, TCI, and TC policy macros integrate with texture/cache configuration, perf counters, cache invalidation, memory policy programming, watchpoints, and clock gating.
- GDS macros integrate with graphics/compute queue setup, GWS/OA resource allocation, atomics, protection-fault reporting, context switching, and global data share debug/perf code.
- VGT/IA/WD macros integrate with draw/DMA packet setup, primitive assembly, tessellation, streamout, geometry shader rings, shader-stage enablement, multi-VGT configuration, front-end status polling, and debug data collection.
- Hardware-derived field names are an ABI-like contract with existing driver code and firmware/hardware documentation; renaming or normalizing them would break consumers that include this header by symbol.

## Risks and Invariants

- A one-bit mask or shift error can program the wrong hardware field. This is especially risky in repeated families such as `SQ_PERFCOUNTER0-15_SELECT`, `GDS_VMID0-15_*`, `GDS_PS0-7_CTXSW_CNT*`, `SX_MRT0-7_BLEND_OPT`, and streamout buffer fields.
- The chunk begins mid-register at `SQC_DSM_CNTL`; any merged report or generator validation must combine prior lines for the complete instruction-cache bank A-C field set.
- The chunk ends mid-register at `WD_DEBUG_REG7`; fields for SE1, spares, arbiter state, event/eop flags, and final busy bits continue in the next chunk.
- Status, busy, overflow, complete, fault, error, trap, interrupt, invalidate, reset, and stall fields may have write-sensitive semantics outside this header. Consumers must not blindly read-modify-write registers whose bits are write-one-to-clear, command-trigger, or handshake bits.
- Clock-gating, power-throttle, reset/debug, shader-stage enable, cache-invalidate, and front-end configuration fields can affect live GPU execution. Incorrect sequencing could cause hangs, corrupted traces, invalid counters, or broken draws.
- Low/high counter and address pairs must be treated coherently. Reading or writing split 64-bit values without the hardware-prescribed order can yield torn values.
- Resource descriptor and instruction encoding fields are data-layout contracts. Incorrect masks can corrupt shader-visible descriptors or produce invalid instruction decoding even if no MMIO write occurs.
- Reserved, unused, and spare fields should generally be preserved. Writing arbitrary values into them can violate hardware requirements.
- Full-width masks such as `0xffffffff` should be handled as unsigned 32-bit quantities to avoid signed-extension or truncation mistakes in consumers.

## Unresolved Cross-Chunk References

- Lines before 13905 contain the start of `SQC_DSM_CNTL`, including `SEL_DATA_ICACHE_BANKA`, `EN_SINGLE_WR_ICACHE_BANKA`, bank B, bank C, and `SEL_DATA_ICACHE_BANKD`. This chunk only sees the tail of that register.
- Companion offset/address definitions for every register in this chunk are outside the requested line range, likely in another generated GFX 8.1 register header.
- Consumer code that determines access ordering, write-one-to-clear behavior, register locking, and firmware interaction is outside this chunk.
- Thread-trace, wave-debug, instruction-decode, GDS allocation, perf-counter, cache-policy, and VGT/WD initialization semantics require cross-reference with AMDGPU driver code and hardware documentation not present here.
- `WD_DEBUG_REG7` continues after line 19051 with additional field definitions; the complete debug-register interpretation needs the next chunk.
- Later chunks are expected to continue WD/front-end debug registers and any remaining GFX 8.1 mask definitions through the end of this oversized header.


### chunk_8f2f21039fd5_0005 lines 19052-21368

# Chunk Research: chunk_8f2f21039fd5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`  
Line range: 19052-21368

## Scope

This chunk is the final slice of the generated AMD GFX 8.1 GCA shift/mask header. It contains C preprocessor constants only: no functions, structs, runtime statements, or conditional branches inside the requested range. The visible API is a set of global `#define` symbols that describe bit masks and bit shifts for GFX 8.1 debug registers, performance counters, and DIDT power-control registers.

The range begins in the middle of `WD_DEBUG_REG7`: line 19052 contains only the trailing `wd_arb_se0_input_fifo_full__SHIFT`, while the matching `_MASK` and earlier `WD_DEBUG_REG7` fields are immediately before this chunk. The range ends at the file-level `#endif /* GFX_8_1_SH_MASK_H */`, so this chunk closes the include guard that was opened earlier in the file.

Within the requested range there are 2,315 `#define` lines across 126 register-prefix groups.

## APIs And Register Families

The exported API follows the generated AMD register-field naming convention:

- `<REGISTER>__<FIELD>_MASK` gives the bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position.

Major visible families:

- `WD_DEBUG_REG7..10`: work-distributor debug fields for shader-engine thread-group inputs, arbiter state and busy bits, pipe data-ready/ready-to-receive handshakes, TF/TTP FIFO status, patch/event/EOP flags, donut/patch switching, accumulated patch count, and TE output FIFO full/empty status for SE0..SE3.
- `IA_DEBUG_REG0..9`: input-assembler debug fields for IA busy state, DMA and high-priority DMA request paths, DMA input/mask/data/request FIFO status, DMA pipeline stages, read-request routing to MC/TC, pipe arbitration, pair-valid fields, event/EOP/null flags, group FIFO and DMA-group state, VGT/IA handshake state, interrupt/interrupt-pipe FIFOs, and draw/subdraw tracking fields.
- `VGT_DEBUG_REG0..36` with gaps: vertex-geometry/tessellation debug fields for pipe handshakes, thread/stream/primitive state, event/EOP/null flags, stream-out and VGT busy state, FIFO occupancy/status, CM state arrays, formatter state, ES/GS ring-buffer space, GS primitive/index counters, tessellation ring/edge/patch control state, and a final single `UNUSED` full-width field in `VGT_DEBUG_REG36`.
- `VGT_PERFCOUNTER*`, `IA_PERFCOUNTER*`, and `WD_PERFCOUNTER*`: performance-counter selector, mode, and 64-bit counter-value halves. VGT and IA counter 0 expose wider selector layouts with `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE`; counter 0 select1 exposes `PERF_SEL2/3` and `PERF_MODE2/3`. Other IA/WD selector registers are simpler `PERF_SEL` plus `PERF_MODE` layouts. Counter low/high data registers are full 32-bit fields.
- `VGT_PERFCOUNTER_SEID_MASK`: selector mask field for shader-engine identity or instance scoping in VGT performance counting.
- `DIDT_IND_INDEX` and `DIDT_IND_DATA`: full-width indirect index/data fields for DIDT access.
- DIDT blocks for `SQ`, `DB`, `TD`, `TCP`, and `DBR`: repeated dynamic-inductive-droop-throttling control layouts. Each block exposes `CTRL0` enable/reset/reference-clock/phase/clock-override bits, `CTRL1` min/max power fields, `CTRL2` max delta and interval fields, `CTRL_OCP` over-current power cap, and three weight registers packing `WEIGHT0..11` as 8-bit lanes.

## Control Flow

There is no runtime control flow. The compile-time flow is declarative:

1. Register fields are emitted as adjacent `_MASK` and `__SHIFT` macro pairs.
2. Register families are grouped by hardware block: WD debug, IA debug, VGT debug, VGT/IA/WD performance counters, then DIDT indirect/control/weight registers.
3. Repeated hardware instances are represented by repeated macro names with numeric suffixes or block prefixes, not loops.
4. The include guard closes at line 21368.

Consumers create executable behavior elsewhere by combining these constants with MMIO/register access helpers and the matching register-address macros. This chunk itself does not read, write, branch on, or validate any hardware state.

## State

The header does not own mutable C state. It encodes compile-time symbolic state for hardware register bit layouts:

- Debug-observation state for WD, IA, and VGT pipelines, including FIFO empty/full bits, data-ready/ready-to-receive handshakes, busy flags, arbiter states, pipeline stage latches, event/null/EOP/EOPG flags, and primitive/thread/patch counters.
- Performance-counter programming state, including event selectors, counter modes, performance modes, engine/instance selection, and 32-bit low/high counter-value halves.
- DIDT control state for several GPU sub-blocks, including enable/reset/reference-clock fields, phase offsets, min/max power thresholds, maximum power delta, short/long interval tuning, OCP maximum power, and 8-bit power weights.

Because these are global preprocessor names, an incorrect mask or shift affects every translation unit that includes this ASIC register contract. There is no type checking or range checking at the macro layer.

## Dependencies

- The matching register-address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h`. It supplies addresses such as `ixWD_DEBUG_REG7`, `mmVGT_PERFCOUNTER0_SELECT`, `ixDIDT_SQ_CTRL0`, and `ixDIDT_DBR_WEIGHT8_11`; this chunk only supplies field positions and masks.
- The include guard, copyright/license header, and earlier register definitions are outside this chunk.
- AMDGPU register access helpers outside this file are needed to combine address macros with these field masks/shifts and to perform MMIO or indexed-register reads/writes.
- Hardware semantics such as reset values, read/write permissions, sticky status behavior, write-one-to-clear rules, side effects, and ASIC-variant applicability are not encoded here.
- Adjacent generated GCA headers (`gfx_8_0_sh_mask.h`, `gfx_7_2_sh_mask.h`, and related enum/default files) provide comparison context but are not substitutes for this GFX 8.1 bit layout.

## Risks And Edge Cases

- The chunk starts mid-register. `WD_DEBUG_REG7__wd_arb_se0_input_fifo_full__SHIFT` is visible at line 19052, but its `_MASK` macro is in the previous chunk at line 19051. A merged per-file report must reconnect that split pair.
- Some register numbering has gaps, for example visible VGT debug groups include `VGT_DEBUG_REG29`, then `VGT_DEBUG_REG31..34`, then `VGT_DEBUG_REG36`. This appears generated and should not be normalized by hand.
- Several fields are named `SPARE`, `UNUSED`, or numbered variants. They are addressable by macros but may be reserved hardware bits; driver code should avoid treating them as stable functional controls unless another source proves otherwise.
- Repeated layouts are similar but not always identical. For example, VGT and IA performance counter 0 selectors use wider/more complex selector fields than IA/WD counters 1..3, so consumers should not infer one generic layout from a neighboring register.
- Debug registers expose live pipeline/FIFO/status state. Misinterpreting a bit can lead to misleading diagnostics, hang triage, or performance-counter analysis even if normal rendering paths are unaffected.
- DIDT fields are power-management related. Incorrect masks for min/max power, interval size, OCP, or weights can affect throttling behavior if used by active programming code.
- Full-width masks such as `0xffffffff` must be handled with unsigned-width assumptions in consumers; sign extension or narrower temporary types can corrupt packed values.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `WD_DEBUG_REG7`, especially the `SE0VGT_WD_thdgrp_send_in`, `wd_arb_se0_input_fifo_re`, `wd_arb_se0_input_fifo_empty`, and `wd_arb_se0_input_fifo_full` definitions that precede line 19052.
- Earlier chunks: include guard opening, file metadata, and all register families before `WD_DEBUG_REG7`.
- External generated address header: `gfx_8_1_d.h` must be consulted to bind these mask/shift macros to MMIO or indexed-register addresses.
- External driver code: actual AMDGPU call sites that program or inspect these registers are outside this chunk, so this report cannot determine which fields are actively used on each GFX 8.1 ASIC path.
- Hardware register database or documentation: authoritative reset values, access types, side effects, and reserved-bit requirements are not visible in this source slice.

