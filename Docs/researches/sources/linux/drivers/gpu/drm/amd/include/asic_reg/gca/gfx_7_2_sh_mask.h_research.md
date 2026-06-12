# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7f289ced8b5c_0001: lines 1-4811
- chunk_37df1d08390c_0002: lines 4812-9362
- chunk_ec2715c8d798_0003: lines 9363-14182
- chunk_075805db6e36_0004: lines 14183-18444

## Synthesized Findings

### chunk_7f289ced8b5c_0001 lines 1-4811

# Chunk Research: chunk_7f289ced8b5c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`  
Line range: 1-4811

## Scope and Role

This chunk is the opening slice of the generated AMD GFX 7.2 register shift/mask header. It contains no executable C code; its API is a set of preprocessor constants that describe bit masks and bit shifts for fields inside graphics core registers. Consumers pair these constants with the matching GFX 7.2 offset header and AMDGPU register read/write helpers to build register values, extract status bits, and perform read-modify-write sequences.

The visible range covers the file license, include guard, and register field definitions for several major GCA blocks: color buffer (`CB_*`), command processor (`CP_*`, `CPC_*`, `CPF_*`, `CPG_*`), depth buffer (`DB_*`), backend/tile configuration (`CC_*`, `GC_USER_*`, `GB_*`), RAS/EDC signature controls, and the beginning of graphics register bus manager status (`GRBM_*`). The chunk ends in the middle of the `GRBM_STATUS2` field family at line 4811.

## Visible APIs

- Lines 1-25 provide the generated-header comment, AMD copyright/license, and include guard `GFX_7_2_SH_MASK_H`.
- Lines 27-980 define color-buffer field masks/shifts. This includes blend constants, `CB_COLOR_CONTROL`, per-render-target `CB_BLEND{0..7}_CONTROL`, `CB_COLOR{0..7}` base/pitch/slice/view/info/attrib/compression/clear fields, target and shader masks, CB hardware-control registers, CB performance counters, clock-gating controls, and CB debug buses.
- Lines 981-1454 begin command-processor definitions for deferred-write/data paths, graphics ring buffers, interrupts/status for ring 0/1/2, device IDs, priority counters, endian swap, VMID selection, CP microcode address/data registers, clock controls, power and memory sleep controls, ECC first-occurrence fields, and PQ write-pointer polling.
- Lines 1489-2296 define CP compute pipe front-end groups: `CPC_*`, `CP_ME{1,2}_PIPE{0..3}_INT_*`, ME pipe priorities, program counter and interrupt routine start addresses, context controls, VMID reset/preempt, CPC/CPF status/busy/stalled fields, MEC controls, scratch access, CPG/CPC/CPF performance counters, draw object/window fields, PRT LOD stats, and several CE/DE counters.
- Lines 2347-2780 define event/fence/statistics, stream-out and pipeline stats addresses, 64-bit low/high primitive and invocation counters, scratch registers, atomic pre-operation fields, append and semaphore addresses, cache coherency controls and status, CP DMA source/destination/control/command fields, and PFP indirect-buffer/load controls.
- Lines 2781-3242 define CP scratch and queue/internal-buffer state: RB/IB/CE offsets and preambles, stalled/busy/stat debug fields, header dumps, MC tag controls, ME control halt/step/invalidate bits, RB read/write pointers, CE/IB/ST base and size registers, ROQ/STQ/MEQ thresholds and availability, queue status registers, interrupt debug, and perfmon controls.
- Lines 3243-3452 define ring/pipe/VMID selectors and the high-priority/compute dispatch queue register API: HPD EOP base/control, MQD base/control, HQD active/VMID/persistent-state/priority/quantum, PQ base/read/write pointer/report/doorbell/control, IB base/read pointer/control, IQ timer/read pointer, dequeue, DMA offload, semaphore/message/atomic fields, and HQ scheduler status.
- Lines 3453-4162 define depth-buffer register fields for Z/stencil read/write bases, depth/stencil surface metadata, render/count/override/EQAA/shader/depth/stencil controls, clear values, HTILE surface, preload, stencil masks, shader-result comparison state, alpha-to-mask, DB performance counters, debug registers, credit/watermark/subtile/FIFO/cacheline/clock controls, Z-pass counts, DB read debug, and occlusion counters.
- Lines 4163-4668 define render-backend redundancy/disable fields, `GB_ADDR_CONFIG`, backend map, GPU ID, RB daisy chain, `GB_TILE_MODE{0..31}` tile-layout fields, and `GB_MACROTILE_MODE{0..15}` macro-tile fields.
- Lines 4669-4732 define graphics-block EDC and RAS signature registers, including EDC force/ded/bypass controls and full-width signatures for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI blocks.
- Lines 4733-4811 define GRBM CAM/remap, timeout/skew/power controls, full `GRBM_STATUS`, and the first part of `GRBM_STATUS2` through `GRBM_STATUS2__ME2PIPE0_RQ_PENDING_MASK`.

## Register Field Structure

The dominant API pattern is `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. The field masks are 32-bit constants without the `L` suffix used by newer generated headers, and full-register data fields use `0xffffffff`. Some generated names intentionally contain doubled suffix words, such as `CB_HW_CONTROL__DISABLE_FULL_WRITE_MASK_MASK` and `RAS_SIGNATURE_MASK__INPUT_BUS_MASK_MASK`, because the hardware field itself is named `*_MASK`.

Several register families are intentionally repeated by instance. `CB_BLEND{0..7}_CONTROL`, `CB_COLOR{0..7}_*`, `CP_RB{0,1,2}_*`, `CP_INT_*_RING{0,1,2}`, `CP_ME{1,2}_PIPE{0..3}_*`, `GB_TILE_MODE{0..31}`, and `GB_MACROTILE_MODE{0..15}` share field layouts or near-layouts across instances. Consumers can use these constants in table-driven code, but the exact register prefix remains part of the API and should not be collapsed casually.

The chunk exposes several sensitive bitfield domains:

- Address fields encoded in alignment units, such as `BASE_256B`, address high halves, and queue pointers shifted by two bits.
- Enable/status/control fields for command rings, interrupts, compute queues, coherency, DMA, semaphores, event writeback, and CP micro-engine halting.
- Graphics memory layout fields in `GB_ADDR_CONFIG`, `GB_TILE_MODE*`, and `GB_MACROTILE_MODE*`, which control pipe count, interleave, bank layout, array/tile modes, tile split, sample split, and macro tile shape.
- Busy/clean/status fields such as `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_STATUS__CP_BUSY_MASK`, `GRBM_STATUS__DB_BUSY_MASK`, and `GRBM_STATUS__CB_BUSY_MASK`, used by hang, idle, reset, and diagnostic paths.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

1. If `GFX_7_2_SH_MASK_H` is not defined, the preprocessor exposes the macro body.
2. Driver code includes this file alongside register address definitions for the GFX 7.2 ASIC generation.
3. Runtime logic in consumers uses these constants with MMIO helpers such as `RREG32`/`WREG32` and bit operations to program or inspect hardware registers.

The visible macros still influence runtime control flow indirectly. For example, `gfx_v7_0.c` uses `CP_ME_CNTL__ME_HALT_MASK`, `CP_ME_CNTL__PFP_HALT_MASK`, and `CP_ME_CNTL__CE_HALT_MASK` to halt or unhalt command processor engines, `CP_HQD_PQ_*` masks/shifts to set up compute queues, `GB_ADDR_CONFIG__ROW_SIZE_*` to derive memory layout, and `GRBM_STATUS*` busy bits to decide whether the graphics block is idle or hung.

## State and Invariants

- The header encodes hardware register layout, not software-owned state. The constants are compile-time ABI between the GFX 7.2 register map and CIK-era AMDGPU/KFD/PM code.
- The line range is internally valid as C preprocessor content but not semantically complete for all started register families. It ends after the mask for `GRBM_STATUS2__ME2PIPE0_RQ_PENDING` and before that field's shift macro.
- Repeated fields preserve fixed bit positions across many instances. For example, `CB_BLENDn_CONTROL` repeats source/dest blend, combine function, enable, and ROP disable fields for render targets 0-7.
- Queue and memory-address fields rely on alignment invariants. Several masks omit low bits or encode values in 256-byte units, so consumers must pass pre-shifted or appropriately aligned addresses as expected by the specific register.
- Interrupt/status groups frequently have parallel enable/status/debug forms. A field-name match does not guarantee identical write semantics; the header only states bit layout.
- Full-width counters and signatures are split into low/high registers where the hardware count is 64-bit. Ordering and snapshot semantics are controlled by consumer code, not by this header.

## Dependencies

- Direct include users in this repository include `amdgpu/gfx_v7_0.c`, `amdgpu/cik.c`, `amdgpu/cik_sdma.c`, `amdgpu/amdgpu_amdkfd_gfx_v7.c`, `amdkfd/kfd_device_queue_manager_cik.c`, `pm/legacy-dpm/kv_dpm.c`, `pm/powerplay/hwmgr/ci_baco.c`, and `pm/powerplay/smumgr/ci_smumgr.c`.
- This header depends conceptually on the matching GFX 7.2 register offset header under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`; masks alone do not name MMIO addresses.
- Runtime consumers depend on AMDGPU register helpers and ASIC-family code paths for register access, read-modify-write sequencing, polling, barriers, queue setup, power management, and reset handling.
- KFD/HQD/MQD queue fields are coupled to compute queue descriptor structs and queue-manager code. The header defines the layout, while queue lifecycle and doorbell semantics live in KFD/AMDGPU code.
- CB/DB/GB tile and surface fields are coupled to GPU memory-layout decisions in CIK graphics setup and to user-mode expectations for render target/depth target programming.

## Risks and Invariants to Preserve

- Any incorrect mask or shift can silently program the wrong hardware bits. The highest-risk fields in this chunk are CP halt/step/invalidate, ring buffer control, interrupt enable/status, HQD/MQD queue setup, semaphore/atomic addresses, CP DMA controls, cache coherency actions, GB address/tile modes, and GRBM busy/status bits.
- The repeated register families invite copy/paste drift. A macro from the wrong instance may compile but target the wrong field name or hide an ASIC-generation mismatch during review.
- Do not normalize generated doubled names like `*_MASK_MASK`; downstream code can depend on exact macro spelling.
- Signedness matters for high-bit masks such as `0x80000000`. Consumer expressions should keep these in unsigned 32-bit register contexts to avoid sign-extension surprises or compiler warnings.
- This chunk includes status and interrupt bits but not the associated clear/poll ordering rules. Treating the masks as proof of write semantics would be unsafe without checking consumer code and hardware programming guides.
- The chunk boundary can mislead automated summarizers: `GRBM_STATUS2` is incomplete here, so a merged report must incorporate the next chunk before documenting all `GRBM_STATUS2` fields.

## Unresolved Cross-Chunk References

- Line 4812 defines `GRBM_STATUS2__ME2PIPE0_RQ_PENDING__SHIFT`; later `GRBM_STATUS2` fields for ME2 pipes, RLC, TC, CPF, CPC, and CPG are outside this chunk.
- Subsequent chunks continue GRBM per-shader-engine status (`GRBM_STATUS_SE*`) and likely many more GCA blocks such as graphics config, RLC, shader, SPI, VGT, PA, and other pipeline registers.
- This chunk does not show the matching register address definitions from the GFX 7.2 offset header, so address-to-mask pairing must be resolved outside the chunk.
- This chunk does not show the call sites that impose locking, reset sequencing, queue ownership, polling timeouts, or read/write side effects for the exposed fields.


### chunk_37df1d08390c_0002 lines 4812-9362

# Chunk Research: chunk_37df1d08390c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`
Line range: 4812-9362

## Scope

This chunk is a generated AMD GCA/GFX 7.2 register mask/shift header segment. It contains only C preprocessor `#define` constants for hardware register bit fields. There are no functions, structs, enums, includes, branches, loops, assignments, or executable statements.

The range starts in the middle of the `GRBM_STATUS2` field list: line 4812 is the `GRBM_STATUS2__ME2PIPE0_RQ_PENDING__SHIFT` half whose matching mask is immediately before the requested range. It then covers GRBM status, reset, debug, register-indexing, interrupt, scratch, and performance-counter fields; PA clip/setup/scissor viewport and debug fields; compute dispatch and compute shader state fields; RLC and RLC SPM fields; SPI pixel/compute/debug/resource/performance fields; and the beginning of CGTS clock-gating/test-control fields. The chunk ends after the first two `CGTS_CU0_LDS_SQ_CTRL_REG` definitions; the rest of that register's field definitions are in the next chunk.

The visible slice has 4,551 lines, all `#define` field-mask or field-shift macros. Most fields are emitted as paired `_MASK` and `__SHIFT` macros. Several field names themselves end in `_MASK`, producing generated names with `_MASK_MASK`, such as `GRBM_PERFCOUNTER0_SELECT__DB_CLEAN_USER_DEFINED_MASK_MASK`.

## APIs And Definitions

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>_MASK` constants for extracting or composing a field's raw bit mask within a 32-bit register.
- `<REGISTER>__<FIELD>__SHIFT` constants for the corresponding least-significant bit position.
- Full-register data fields use `0xffffffff` masks and shift `0x0`, such as counter low/high words, scratch registers, debug data registers, viewport scale/offset data, shader program addresses, and user data registers.
- Repeated register families encode hardware lanes, shader engines, viewports, counters, shader inputs, compute queues, and compute units by suffix number, for example `GRBM_STATUS_SE0` through `GRBM_STATUS_SE3`, `PA_CL_VPORT_*_0` through `_15`, `SPI_PS_INPUT_CNTL_0` through `_31`, and `SPI_RESOURCE_RESERVE_CU_0` through `_11`.

Major visible register groups are:

- `GRBM_*` fields for graphics register bus manager status, soft reset bits, debug index/data, GFX instance/SE/SH selection and broadcast writes, clock gating delays, read-error attribution, interrupt enables, global and per-SE performance counter selection, counter low/high words, scratch registers, and the `GRBM_NOWHERE` sink register.
- `PA_CL_*` fields for clipper viewport transforms, vertex output control, NaN/Inf handling, clip/cull controls, guard-band adjust registers, user clip planes, point radius/size/cull radius, clipper enhancements, and reset/debug controls.
- `PA_SU_*` fields for setup vertex control, point/line controls, primitive filtering, polygon offset controls, screen offset, line stipple state, and setup performance counters.
- `PA_SC_*` fields for scan converter antialiasing sample locations and masks, centroid priority, clip rectangles, edge rules, line and stipple control, mode controls, raster configuration, scissor/window/viewport bounds, viewport depth ranges, enhancement and FIFO sizing, EOV/stipple/screen-extent state, performance counters, trap-screen controls, and status/depth controls.
- `CGTT_PA_CLK_CTRL` and `CGTT_SC_CLK_CTRL` clock-control fields for PA and SC clock-gating/override state, followed by PA/SU/SC debug select/data registers and numerous clipper/setup/SXIFCCG debug registers.
- `COMPUTE_*` fields for dispatch initiator bits, grid dimensions, start/restart coordinates, per-dimension thread counts, pipeline/perf enable, program/TBA/TMA addresses, program resource limits, VMID, static thread management per shader engine, temporary ring size, thread trace enable, miscellaneous reserved fields, and 16 compute user data registers.
- `CSPRIV_*` fields for compute-private connect and thread-trace target/event fields.
- `RLC_*` fields for run-list controller control/debug, memory-controller control, status, safe mode, soft reset, memory sleep, perf monitor controls/counters, load balancing, GPM microcode and statistics, GPU clock capture, clock selection, power-gating controls, thread priority/enable/VMID, CGTT overrides, dynamic/static power-gating status and requests, load-balance CU masks and parameters, SMU PG controls, SERDES read/write controls and busy masks, GPM scratch/log/general registers, SPM VMID/interrupt/debug/perf monitor ring and sample-delay fields, mux selectors, and segment threshold.
- `SPI_*` fields for pixel shader input interpolation controls, input enable/address bitmaps, VS/PS input and barycentric controls, temporary ring size, shader position/Z/color formats, arbitration priorities and cycles, CDBG system controls for graphics/HP3D/compute pipes, wave-control percentages, graphics debug trap configuration and trap addresses, reset and compute queue reset, per-CU resource reservation and enable fields, PS max wave ID, SPI global config/debug controls, debug read/busy status, performance counter selects/select1/bins/data, and secondary config controls.
- `CGTS_*` fields at the end for state-machine control, read mux/data registers, TCC disable masks, user TCC disable masks, CU0 SP0 control, and the beginning of CU0 LDS/SQ control.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU register access code and register packing/unpacking helpers.

The typical consuming flow is:

1. A GFX 7.2 driver source includes this mask/shift header with the matching offset header.
2. Code reads a hardware register or prepares a register value using symbolic field names.
3. A field is extracted with the `_MASK` and `__SHIFT` pair, or composed by shifting a value and masking it into the target register word.
4. The resulting register value is written, polled, logged, or compared by the AMDGPU runtime.

This chunk changes driver behavior only indirectly. A wrong macro value can make otherwise valid C code inspect or modify the wrong bits in GRBM, PA, compute, RLC, SPI, or CGTS hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe static bit layouts for GFX 7.2 hardware registers.
- Fields cover status-only state such as busy/ready/error bits, control state such as soft reset and debug overrides, shader and compute dispatch state, viewport/scissor/clip state, resource allocation state, and performance counter selection/data.
- Full-register `DATA`, `PERFCOUNTER_*`, address, dimension, user-data, and scratch fields expose complete 32-bit payloads; consumers must know from external hardware rules whether each register is read-only, write-only, read/write, latched, or side-effecting.
- Repeated per-engine and per-unit state is represented by distinct macro names rather than arrays. Examples include four shader engines in GRBM/PA/RLC contexts, 16 clip/scissor/viewports, 32 SPI pixel shader input controls, up to 8 compute debug pipe percentages, and 12 SPI resource reservation CU slots.
- Many fields represent hardware control planes with substantial effects when written by consumers: GRBM soft reset, `GRBM_GFX_INDEX` broadcast selection, compute program/resource registers, RLC power-gating and SERDES controls, SPI trap/debug/config/resource reservations, and CGTS clock-gating/test overrides.

## Dependencies

- This header depends on the generated AMD register naming convention used throughout AMDGPU: register name, double underscore, field name, and `_MASK` or `__SHIFT` suffix.
- It must remain in sync with the sibling offset header for GFX 7.2 registers. This chunk supplies bit positions only; it does not define register addresses.
- Consumers depend on common AMDGPU bitfield helpers or open-coded mask/shift operations. The macros are raw constants and do not enforce value range, signedness, access permission, or reserved-bit handling.
- Hardware semantics are external to this file. Reset values, legal enum values, write-one-clear behavior, read side effects, ordering rules, and required quiesce/idle conditions must be resolved from AMD hardware docs or the consuming AMDGPU code.
- The file has no local includes in this range, so all dependencies are by macro naming contract rather than by C declarations.
- Neighboring chunks are needed for complete definitions of registers split by line-range boundaries, especially `GRBM_STATUS2` at the start and `CGTS_CU0_LDS_SQ_CTRL_REG` at the end.

## Risks And Invariants

- Exact generated bit layout is the key invariant. A one-bit mask or shift error compiles cleanly but can read the wrong status bit or write a control value into an unrelated field.
- `_MASK` and `__SHIFT` macros must stay paired. Missing one half breaks consumers that use both symbolic names.
- Register-family repetition is intentional. Apparent duplication across `GRBM_STATUS_SE*`, `GRBM_SE*_PERFCOUNTER_SELECT`, `PA_CL_VPORT_*`, `PA_SC_VPORT_SCISSOR_*`, `SPI_PS_INPUT_CNTL_*`, `SPI_RESOURCE_RESERVE_CU_*`, and performance counter low/high registers should not be deduplicated by hand.
- Generated names with `_MASK_MASK` are not typos in this chunk; they arise when the hardware field is named `*_MASK`. Renaming these would break token-pasting or direct macro users.
- Broadcast and selector fields are high risk when used by consumers. `GRBM_GFX_INDEX__SE_BROADCAST_WRITES_MASK`, `SH_BROADCAST_WRITES`, and `INSTANCE_BROADCAST_WRITES` influence the addressing scope of later register writes, not just a local register value.
- Soft reset, debug override, power-gating, clock-gating, SERDES, trap, and compute queue reset fields require sequencing outside this file. The macros do not encode whether hardware must be idle, fenced, or firmware-owned before a write.
- Full-width `0xffffffff` data fields can invite unmasked writes by consumers. Correctness depends on external code preserving reserved bits where required.
- The chunk boundary is not semantically aligned. Treating this slice as independently complete would miss one `GRBM_STATUS2` mask before the range and most `CGTS_CU0_LDS_SQ_CTRL_REG` fields after the range.

## Unresolved Cross-Chunk References

- Previous chunk: `GRBM_STATUS2__ME2PIPE0_RQ_PENDING_MASK` is immediately before this range, and the earlier `GRBM_STATUS2` fields for command FIFO availability and pending requests start before line 4812.
- Previous chunk: the preceding `GRBM_STATUS` field list defines the broader GRBM busy/active context that leads into `GRBM_STATUS2`.
- Next chunk: `CGTS_CU0_LDS_SQ_CTRL_REG` continues after line 9362 with LDS override/busy/LS/SIMD-busy fields and SQ fields, so only the `LDS_MASK` and `LDS__SHIFT` pair is visible here.
- Next chunk: later CGTS CU control registers and the remainder of the generated header are needed to understand whether the CU0 SP/LDS/SQ pattern repeats for more units.
- External consumers are required to resolve how these masks are applied in runtime code, including register address selection, locking, firmware coordination, idle polling, and read/modify/write preservation.


### chunk_ec2715c8d798_0003 lines 9363-14182

# Chunk Research: chunk_ec2715c8d798_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`  
Line range: 9363-14182

## Scope

This chunk is a generated AMD GFX 7.2 shader/register bitfield header slice. It contains only C preprocessor constants of the form `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`; there are no functions, structs, enums, inline helpers, control statements, or storage definitions in this range.

The range begins inside the `CGTS_CU0_LDS_SQ_CTRL_REG` field list, after its `LDS_MASK` and `LDS__SHIFT` definitions from the previous chunk. It then covers compute-unit clock-gating/test registers, SPI shader dispatch/programming registers, SQ/SQC configuration and debug registers, SX/TCC/TCA/TCS/TA/TD/TCP blocks, and ends at the first field of `TC_CFG_L1_LOAD_POLICY0`. Register address macros such as `mmCGTS_CU0_LDS_SQ_CTRL_REG` are not defined here; consumers pair this file with `gfx_7_2_d.h` or, in some CIK paths, `gfx_7_0_d.h`.

## APIs And Constants

The public surface is the macro namespace exported by the header:

- `CGTS_CU*_...` constants for CU0-CU15 clock/test controls, including SP0/SP1, LDS/SQ, TA/SQC or TA-only, and TD/TCP fields. The common low half uses unit fields like `SP00`, `LDS`, `TA`, or `TD`; the upper half uses paired fields like `SP01`, `SQ`, `SQC`, or `TCP`, with repeated `OVERRIDE`, `BUSY_OVERRIDE`, `LS_OVERRIDE`, and `SIMDBUSY_OVERRIDE` bit definitions.
- `CGTT_*_CLK_CTRL` constants for SPI, PC, BCI, SQ, SQG, and SX clock control fields.
- `SPI_*` constants for wavefront lifetime counters/status, slave debug busy bits, load-balancer registers, GDS credits, export/scoreboard sizing, trap screen ranges, shader base/metadata/program pointer registers, shader program resource words, late allocation, and per-stage user-data registers.
- `SQ_*` and `SQC_*` constants for shader queue/configuration, SQC cache policy, interrupt controls, performance counters, power throttle, thread trace setup/status/word decoders, load-balance counters, SECDED/DED reporting, buffer/image resource descriptors, image samplers, flat scratch, indirect command/data, wave debug state, memory bases/configuration, and instruction encoding fields.
- `SX_*` constants for SX clock controls, debug busy words, debug mode, and performance counters.
- `TCC_*`, `TCA_*`, and `TCS_*` constants for cache control, EDC/redundancy, clock control, and performance counter select/value registers.
- `TD_*` and `TA_*` constants for texture data/address control, status, debug index/data, performance counters, scratch, base addresses, and FIFO/busy status fields.
- `SH_*` constants for hidden private base VMID and static memory configuration.
- `TCP_*` constants for invalidation/status/control, channel steering, address configuration, credits, performance counters, buffer address hashing, and EDC counters.
- The chunk-ending `TC_CFG_L1_LOAD_POLICY0__POLICY_0_MASK` and `__SHIFT` pair begins an L1 load policy field series continued in the next chunk.

These macros are intended for direct bit manipulation in register programming code, usually combined as `(value << FIELD__SHIFT) & FIELD_MASK`, or used with existing AMDGPU helpers that take register addresses from `_d.h` headers and bit fields from `_sh_mask.h`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes the macros available to C translation units, and all behavior happens in downstream code that reads, writes, masks, shifts, or composes GPU register values.

The logical ordering in the file is hardware-block oriented rather than executable:

- Lines 9363-10820 finish the `CGTS_CU0_LDS_SQ_CTRL_REG` entry and list clock/test controls for CU0-CU15.
- Lines 10821-11688 cover CGTT clock controls and a broad SPI shader-stage programming block, including PS, VS, GS, ES, HS, and LS resource/user-data registers.
- Lines 11689-13192 cover SQ/SQC configuration, counters, thread tracing, wave debug state, memory configuration, and instruction word field decoders.
- Lines 13193-13598 cover SX clock/debug/performance fields.
- Lines 13599-13862 cover TCC/TCA/TCS cache-control and performance counter fields.
- Lines 13863-14024 cover TA/TD control, status, debug, perf counter, base-address, and scratch fields.
- Lines 14025-14182 cover SH static/private-memory fields and the start of the TCP/TC cache-policy region.

## State And Data Flow

The chunk defines no mutable state and performs no data movement. Its data flow is compile-time substitution: each macro expands to an integer literal mask or shift amount.

The field naming scheme encodes the intended data flow:

- `*_MASK` constants identify the target bit span inside a 32-bit register word.
- `*__SHIFT` constants identify the least-significant bit position of that field.
- Single-bit fields use masks such as `0x1`, `0x80`, or `0x80000000`; multi-bit fields use contiguous spans such as `0x3c0`, `0xff000`, `0x1c0000`, or `0xf0000000`.
- Full-width data/counter fields use `0xffffffff` with shift `0x0`, for example performance counter low/high words, debug data, scratch, and base-address low words.

Important downstream state categories represented by these fields include shader program resource state (`VGPRS`, `SGPRS`, priority, float mode, cache control, LDS size, scratch enable), per-stage user SGPR/user-data apertures, SQ wave status/debug state, thread trace capture state, cache/TCP invalidation and channel steering state, TA/TD busy/debug state, and hardware performance counter select/mode/value state.

## Dependencies

This header slice depends on the rest of `gfx_7_2_sh_mask.h` for include guards and adjacent field groups. The requested range itself does not show the file prologue or epilogue.

Consumers commonly include this header with matching register address and enum headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h` provides `mm...` register address macros for many names whose fields are defined here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h` provides symbolic enum values for some fields programmed with these masks and shifts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c`, `cik_sdma.c`, `amdgpu_amdkfd_gfx_v7.c`, KFD CIK queue management, legacy DPM, CI powerplay, and CI SMU manager paths include `gfx_7_2_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c` includes this mask header together with `gfx_7_0_d.h`, so some consumers intentionally mix GFX 7.0 addresses with GFX 7.2-style field masks.

The macros also implicitly depend on AMD GFX7 hardware register layout. No type checking ties a mask to its register address, so correctness comes from using the matching register name prefix and the appropriate ASIC generation.

## Risks And Edge Cases

- The chunk starts mid-register: `CGTS_CU0_LDS_SQ_CTRL_REG__LDS_MASK` and `__SHIFT` are at lines 9361-9362, outside this range. A per-file report must merge those two lines with this chunk to describe the full register.
- The chunk ends mid-register family: only `TC_CFG_L1_LOAD_POLICY0__POLICY_0` is visible; `POLICY_1` through later policy fields continue after line 14182.
- Because these are untyped macros, accidental use of a field mask with the wrong `mm...` register compiles cleanly and can silently program unrelated hardware bits.
- Several register families repeat nearly identical field layouts across stages, CUs, or counter slots. Copy/paste or generated-data mistakes are hard to detect by inspection, especially in CU0-CU15 `CGTS_*`, SQ performance counter, and shader-stage `SPI_SHADER_*` blocks.
- Some field names encode hardware block acronyms (`SQ`, `SQC`, `SPI`, `SX`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `TCS`) without local comments. A reader needs the AMD register manuals or adjacent driver code to know valid values, reset values, side effects, and programming order.
- Full-width masks such as `0xffffffff` are used as plain integer literals. In normal unsigned register code this is expected, but signed intermediate expressions or format assumptions in consumers can still cause review confusion.
- Status/debug/performance fields are not self-describing for access semantics. The header does not say which fields are read-only, write-one-to-clear, latch-on-read, privileged, broadcast, per-SE, or indexed through another register.
- CIK/GFX7 code includes a mixture of `gfx_7_0_d.h`, `gfx_7_2_d.h`, and `gfx_7_2_sh_mask.h`. That is established in this driver, but it raises the risk that a future edit assumes all address and field headers are from the same generated source.

## Unresolved Cross-Chunk References

- Lines before 9363 are needed to complete `CGTS_CU0_LDS_SQ_CTRL_REG` and to see the immediate predecessor `CGTS_CU0_SP0_CTRL_REG`.
- Lines after 14182 are needed to complete `TC_CFG_L1_LOAD_POLICY0` and the following TC policy/cache field definitions.
- The file-level include guard, generation provenance, and any comments outside this range are not visible in the chunk.
- Register address macros for all field prefixes in this chunk are external to this file, mainly in `gfx_7_2_d.h` or `gfx_7_0_d.h`.
- Enum/value definitions for valid field encodings are outside this range, often in `gfx_7_2_enum.h` or hardware documentation.
- Actual control-flow and side effects are in downstream AMDGPU/KFD/DPM/SMU code that includes this header and performs MMIO register reads/writes; this chunk only exposes the bitfield constants those users consume.


### chunk_075805db6e36_0004 lines 14183-18444

# Chunk Research: chunk_075805db6e36_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`
Line range: 14183-18444

## Scope

This chunk is the final slice of the GFX 7.2 generated register shift/mask header. It contains 4,260 visible `#define` lines and the closing `#endif /* GFX_7_2_SH_MASK_H */`; there are no functions, structs, enums, branches, loops, or executable statements.

The range starts in the middle of `TC_CFG_L1_LOAD_POLICY0`: `POLICY_0` is defined at lines 14181-14182 immediately before this chunk, while this chunk begins at `POLICY_1`. It then covers texture cache policy and watchpoint fields, clock-gating controls, GDS configuration/debug/performance fields, VGT/IA/WD draw and geometry/tessellation fields, large debug-register banks, performance-counter selectors and counters, and the final DIDT control/weight groups for SQ, DB, TD, and TCP.

The local API convention is:

- `REGISTER__FIELD_MASK` is the packed bit mask for a hardware register field.
- `REGISTER__FIELD__SHIFT` is the field's least-significant bit position.
- Consumers pair these names with matching register-offset macros from the same GFX 7.2 register header set.

## APIs And Data Defined

The public surface is preprocessor constants for composing and decoding GFX 7.2 MMIO or indirect-register values. Major visible register families include:

- Texture/cache policy controls: `TC_CFG_L1_LOAD_POLICY0/1`, `TC_CFG_L1_STORE_POLICY`, `TC_CFG_L2_LOAD_POLICY0/1`, `TC_CFG_L2_STORE_POLICY0/1`, `TC_CFG_L2_ATOMIC_POLICY`, and `TC_CFG_L1/L2_VOLATILE`. Load/store/atomic policy registers pack repeated policy fields across the full 32-bit word.
- TCP watchpoints and cache debug controls: `TCP_WATCH[0-3]_ADDR_H/L` and `TCP_WATCH[0-3]_CNTL` define watched address, mask, VMID, mode, and valid bits.
- Clock-gating controls: `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCP_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, and `CGTT_WD_CLK_CTRL` share `ON_DELAY`, `OFF_HYSTERESIS`, and `SOFT_OVERRIDE[7:0]` layouts.
- TCI and GDS controls: `TCI_STATUS`, `TCI_CNTL_1/2`, `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE*`, protection-fault registers, SECDED counters, debug read/write windows, atomics, GWS/OA resource controls, VMID base/size/resource mappings, reset masks, and compute max wave ID.
- GDS debug and performance counters: `GDS_DEBUG_REG0` through `GDS_DEBUG_REG6`, `GDS_PERFCOUNTER[0-3]_SELECT`, `GDS_PERFCOUNTER[0-3]_LO/HI`, and `GDS_PERFCOUNTER0_SELECT1`.
- Draw, DMA, index, primitive, tessellation, geometry-shader, streamout, and shader-stage setup: `VGT_DRAW_INITIATOR`, `VGT_EVENT_INITIATOR`, `VGT_DMA_*`, `VGT_INDEX_TYPE`, `VGT_NUM_*`, `VGT_PRIMITIVE*`, `VGT_GROUP_*`, `VGT_GS_*`, `VGT_CACHE_INVALIDATION`, `VGT_STRMOUT_*`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, `IA_MULTI_VGT_PARAM`, ring sizes, and item sizes.
- IA, VGT, and WD status/debug controls: `IA_CNTL_STATUS`, `WD_CNTL_STATUS`, `GFX_PIPE_CONTROL`, `GFX_PIPE_PRIORITY`, `VGT_DEBUG_CNTL/DATA`, `IA_DEBUG_CNTL/DATA`, `WD_DEBUG_CNTL/DATA`, `VGT_CNTL_STATUS`, and primitive-configuration mirrors.
- Large debug-register banks: `WD_DEBUG_REG0` through `WD_DEBUG_REG5`, `IA_DEBUG_REG0` through `IA_DEBUG_REG9`, and `VGT_DEBUG_REG0` through `VGT_DEBUG_REG35`. These expose internal busy flags, FIFO states, handshake bits, counters, state-machine fields, tessellation/ring-processing state, and request/return readiness signals.
- Performance-counter controls and outputs: `VGT_PERFCOUNTER_SEID_MASK`, `VGT_PERFCOUNTER[0-3]_SELECT`, `VGT_PERFCOUNTER[0-1]_SELECT1`, `VGT_PERFCOUNTER[0-3]_LO/HI`, equivalent `IA_PERFCOUNTER*` definitions, and `WD_PERFCOUNTER*` definitions.
- DIDT indirect and per-block power controls: `DIDT_IND_INDEX`, `DIDT_IND_DATA`, and repeated `DIDT_{SQ,DB,TD,TCP}_CTRL0/1/2` plus `DIDT_{SQ,DB,TD,TCP}_WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11`.

## Control Flow

There is no direct control flow in this chunk. The constants affect runtime behavior only when included by AMD GPU driver code that performs register reads, writes, or read-modify-write operations.

Typical consuming flow is:

1. GFX 7.x driver or power-management code includes `gca/gfx_7_2_sh_mask.h` together with `gca/gfx_7_2_d.h`.
2. Code selects a register offset such as `mmGDS_GWS_VMID0`, `ixDIDT_TCP_CTRL0`, or a VGT/IA/WD register from the matching offset header.
3. The driver shifts a value by `REGISTER__FIELD__SHIFT`, masks it with `REGISTER__FIELD_MASK`, and writes the resulting 32-bit value through MMIO, packet emission, or DIDT indirect helpers.
4. Hardware state changes in the GFX 7.2 texture cache, GDS/GWS/OA, input assembler, vertex grouper/tessellator, work distributor, performance monitor, or DIDT power-management block.

Because these are macros, bad values generally fail silently at compile time and manifest as incorrect hardware programming or broken diagnostics.

## State And Data Effects

The header itself has no mutable C state. It describes mutable hardware state controlled elsewhere.

Hardware state represented by this chunk includes:

- L1/L2 texture-cache load, store, atomic, and volatile policy bits.
- Four TCP address watchpoints scoped by high/low address, mask, VMID, mode, and valid state.
- Clock-gating timing and software override state for texture/data/GDS/VGT/IA/WD blocks.
- GDS memory layout, VMID allocation, GWS and OA resource ownership, GDS atomics, protection-fault reporting, SECDED counters, reset controls, and debug read/write ports.
- Draw initiation, event generation, DMA index fetch, primitive topology, instancing, vertex reuse, tessellation parameters, geometry-shader ring sizing, streamout buffer state, shader-stage enablement, and multi-VGT parameters.
- IA/VGT/WD busy/status signals, debug mux selection, internal FIFO states, per-pipe handshake state, tessellation/fetch/ring debug state, and low/high halves of performance counters.
- DIDT enable/reset/reference-clock controls, min/max power limits, max power delta, interval sizing, long-term ratio, and per-block weight tables for SQ, DB, TD, and TCP.

Names containing `STATUS`, `CNT`, `COMPLETE`, `FAULT`, `DEBUG_DATA`, `PERFCOUNTER*_LO/HI`, `BUSY`, `EMPTY`, `FULL`, `VALID`, `ACK`, `DONE`, or `*_OUT` are likely status/readback-oriented by convention. Names containing `CNTL`, `CONFIG`, `CONTROL`, `RESET`, `EN`, `MASK`, `CLR`, `SELECT`, `MODE`, `BASE`, `SIZE`, `OFFSET`, `OP`, `SRC`, `DST`, `CTRL`, or `WEIGHT` are likely programming/control fields. Access permissions, reset defaults, and write-one-to-clear semantics are not encoded in this sh/mask header.

## Dependencies

- Matching GFX 7.2 register offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h`; enum values are in `gfx_7_2_enum.h`.
- Direct include users found in this tree include `amdgpu/gfx_v7_0.c`, `amdgpu/cik.c`, `amdgpu/cik_sdma.c`, `amdgpu/amdgpu_amdkfd_gfx_v7.c`, `amdkfd/kfd_device_queue_manager_cik.c`, `pm/legacy-dpm/kv_dpm.c`, `pm/powerplay/hwmgr/ci_baco.c`, and `pm/powerplay/smumgr/ci_smumgr.c`.
- The DIDT fields in this chunk are actively used by `pm/legacy-dpm/kv_dpm.c` to enable or disable SQ/DB/TD/TCP DIDT blocks through `RREG32_DIDT` and `WREG32_DIDT`.
- Related powerplay code, including `smu7_powertune.c`, programs DIDT control tables using the same field naming convention, but some fields used there are supplied by nearby headers or local compatibility definitions rather than this exact chunk alone.
- GDS VMID/GWS/OA fields are paired with GFX 7 ring setup and packet-emission logic in `gfx_v7_0.c`; later-generation files use similar names but different `gc_*`/`gfx_*` header sets and must not be mixed with GFX 7.2 offsets.
- The source of truth is likely AMD's generated ASIC register database. This file is a generated C projection and does not contain semantic descriptions beyond token names and bit positions.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit mask or shift error can target the wrong hardware field while still compiling.
- The first register in the chunk is incomplete locally: `TC_CFG_L1_LOAD_POLICY0__POLICY_0_*` is immediately before the requested start line. Any completeness check must include the previous chunk.
- Repeated policy fields, VMID arrays, performance counters, and debug registers are copy/paste-sensitive. Similar names often differ only by index, block prefix, or high/low suffix.
- GDS fields configure per-VMID memory and synchronization resources. Wrong base, size, GWS, OA, or reset fields can corrupt isolation between queues or VMIDs.
- Watchpoint fields combine address bits, VMID, mode, and valid state. Setting `VALID` with an unintended address or mask could create confusing debug traps or missed watch events.
- Clock-gating `SOFT_OVERRIDE` fields can hold hardware blocks on or off. Misprogramming may affect power management, idle detection, or block availability.
- Debug-register fields expose internal state and may not be stable ABI for normal driver logic. Using them for functional decisions is riskier than using documented status/control registers.
- DIDT control fields affect dynamic power tuning. Enabling DIDT with wrong min/max power, interval, or weight settings can cause performance or stability regressions.
- Names and spellings are API. Generated tokens such as `CNTR_MODE`, `PERF_SEL1`, `TF_PARAM`, `GWS`, `OA`, `SECDED`, and lowercase debug-signal fragments must not be normalized without updating every macro consumer.

## Unresolved Cross-Chunk References

- Lines 14181-14182 define `TC_CFG_L1_LOAD_POLICY0__POLICY_0_MASK` and `TC_CFG_L1_LOAD_POLICY0__POLICY_0__SHIFT`, so the full `TC_CFG_L1_LOAD_POLICY0` register definition starts before this chunk.
- Earlier TCP, TCA/TCC/TCP buffer, and EDC registers precede this range; the chunk starts after `TCP_EDC_COUNTER` and cannot describe the full texture-cache register group.
- Register offsets, index-space distinctions (`mm*` versus `ix*`), packet register ranges, reset values, and access restrictions are outside this sh/mask chunk and require `gfx_7_2_d.h`, driver call sites, or hardware documentation.
- The debug-register names reveal internal IA/VGT/WD signals, but the state-machine semantics and legal interpretation of those signals are not defined in this header.
- Similar GDS, VGT, IA, WD, and DIDT fields exist in GFX 8 and GC 9+ headers with evolved layouts. Cross-generation compatibility cannot be inferred from this chunk alone.

