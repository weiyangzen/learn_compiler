# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_835e79c3e0d8_0001: lines 1-2608
- chunk_530f9989f169_0002: lines 2609-5212
- chunk_ad46235e14bd_0003: lines 5213-7810
- chunk_ad2a8813e409_0004: lines 7811-10413
- chunk_c26ade21a461_0005: lines 10414-13013
- chunk_93cc0e31a0cd_0006: lines 13014-13922

## Synthesized Findings

### chunk_835e79c3e0d8_0001 lines 1-2608

# Chunk Research: chunk_835e79c3e0d8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 1-2608

## Scope

This chunk is the opening slice of the generated SDMA 4.4.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_sdma_4_4_0_SH_MASK_HEADER` include guard, declares the `sdma0_sdma0dec` address block, and then defines bitfield shift and mask macros for SDMA0 registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover SDMA0 global/public controls, status and error reporting, UTCL1 translation/cache controls, performance counters, RAS-related fields, the GFX and PAGE queue contexts, complete RLC queue contexts 0-5, and the beginning of RLC6. The chunk ends after `SDMA0_RLC6_MIDCMD_DATA3__DATA3_MASK`, while the rest of the RLC6 mid-command data group continues in the next chunk.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named like `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` constants define the low bit position for a register field; `*_MASK` constants define the field mask within the 32-bit register value. Examples include `SDMA0_POWER_CNTL__PG_CNTL_ENABLE_MASK`, `SDMA0_GFX_RB_CNTL__RB_SIZE__SHIFT`, and `SDMA0_RLC6_MIDCMD_DATA3__DATA3_MASK`.
- The chunk contains 2,113 visible `#define` lines, including the include guard, and 464 `//SDMA0_*` register section comments.
- Most full-width data registers use shift `0x0` and mask `0xFFFFFFFFL`, for example microcode data, ring base/ptr high and low words, dummy registers, scratch RAM data, and mid-command payload words.
- Address or pointer low-word fields encode alignment in the mask and shift: ring read-pointer writeback low addresses and write-pointer poll low addresses use shift `0x2` with `0xFFFFFFFCL`; indirect buffer base low registers use shift `0x5` with `0xFFFFFFE0L`; IB offsets use shift `0x2` with `0x003FFFFCL`.
- Queue control blocks share a repeated shape across `GFX`, `PAGE`, and `RLC0` through the visible part of `RLC6`: ring-buffer control, base, read/write pointers, write-pointer polling, read-pointer writeback address, IB control/base/size/offset, skip count, context status, doorbell state/log/offset, watermarks, CSA address, preemption, AQL control, minor pointer update, mid-command data words, and mid-command control.

Major visible register families include:

- Global SDMA0 controls: microcode address/data, VF enable, context group boundary, power control, clock control/status, general control, chicken bits, graphics address configuration, read-pointer/IB fetch helpers, program stream, freeze, phase quantums, BA threshold, ID/version, and physical address registers.
- Status and diagnostics: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `ERROR_LOG`, `RAS_STATUS`, `CLK_STATUS`, and EDC counters.
- UTCL1 translation/cache state: control, watermarks, read/write status, invalidation registers, read/write XNACK status, timeout, page fields, and related ordering controls.
- Performance and credit controls: SDMA perf-counter configuration/result/misc/counter registers, F32 controls/counter, credit control, ULV control, and burst/HBM page configuration.
- RAS field macros consumed by RAS tables, especially `SDMA0_EDC_COUNTER`, `SDMA0_EDC_COUNTER2`, `SDMA0_RAS_STATUS`, and `SDMA0_STATUS4_REG`.
- Queue and context blocks for the GFX ring, PAGE ring, and RLC compute queues 0-6. RLC0 through RLC5 are complete in this chunk; RLC6 is partial.

## Control Flow

There is no runtime control flow in this header chunk. The macros are consumed by C code during compilation to compose register values and extract field values.

The typical consuming flow is:

1. SDMA 4.4 code includes `sdma_4_4_0_offset.h` for register offsets and this file for field shifts/masks.
2. Register access helpers such as `SOC15_REG_FIELD(...)`, `REG_SET_FIELD(...)`, `REG_GET_FIELD(...)`, and direct bit operations paste a register and field name into the `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK` macros.
3. Driver code reads or writes an MMIO register using the offset header, then uses these masks and shifts to update only selected bits.
4. The hardware-visible control flow happens in consumers: enabling rings, doorbells, IBs, preemption, writeback polling, power gating, clock gating, UTCL1 invalidation, and RAS status collection.

The chunk therefore affects control flow indirectly. A wrong shift or mask can enable the wrong bit, fail to clear a sticky status bit, corrupt a queue pointer field, or make a poll condition test the wrong hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout for SDMA0 of the SDMA 4.4.0 IP block.
- State affected by consumers includes SDMA power and clock behavior, command processor control bits, microcode access, virtual-function enablement, UTCL1 memory translation behavior, ordering policy, RAS/EDC counters, performance counters, ring-buffer state, IB execution state, writeback address state, doorbell capture/logging, queue watermarks, AQL packet handling, CSA addresses, and preemption/mid-command save state.
- Queue fields are especially stateful: `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, writeback enable/timer bits, poll frequency/idle count, doorbell enable/captured bits, context idle/expired/preempted flags, and `IB_PREEMPT` all drive live queue scheduling and synchronization.
- Several fields intentionally expose packed status values rather than single bits, such as exception fields, XNACK fields, outstanding counters, fail counts, and SPLIT_STATE in mid-command control.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes this header with the matching `sdma_4_4_0_offset.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`; it provides the `regSDMA0_*` offsets that pair with these field definitions.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_default.h`, which supplies reset/default register values for the same IP generation.
- Consumers depend on SOC15 and AMDGPU register helper macros from files such as `soc15.h` and core AMDGPU headers. These helpers expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- `sdma_v4_4.c` uses visible RAS field macros through `SOC15_REG_FIELD(SDMA0_EDC_COUNTER, ...)` and `SOC15_REG_FIELD(SDMA0_EDC_COUNTER2, ...)` when building the SDMA RAS field table.
- Related SDMA/KFD code in other IP generations uses the same macro shape for ring-control and queue-context fields, so this header must stay compatible with shared helper assumptions even when this particular file is only for SDMA 4.4.0.

## Risks And Invariants

- The main invariant is exact generated-register-layout fidelity. Any numeric change to a shift or mask can silently redirect a field update to the wrong bits of a live hardware register.
- Shift and mask pairs must describe the same bit range. Consumers commonly combine them through generic macros, so a correct mask with an incorrect shift, or the reverse, can corrupt neighboring fields.
- The generated macro names are part of the API. Renaming `SDMA0_RLC0_RB_CNTL__RB_ENABLE_MASK`, changing instance prefixes, or changing field suffix spelling can break token-pasting consumers at compile time.
- Repeated queue-context blocks must remain structurally aligned across `GFX`, `PAGE`, and `RLC0`-`RLC7`. Copy/paste or regeneration drift in one RLC instance could compile while only breaking a subset of hardware queues.
- The `*_LO` address masks encode alignment requirements. Relaxing masks such as `0xFFFFFFFCL` or `0xFFFFFFE0L` would let software program invalid low address bits; tightening them could truncate valid addresses.
- Full-width masks with `L` suffix rely on consumers treating the values as 32-bit register fields. Signedness-sensitive code should avoid assuming these are positive signed integers when high bits are set, such as `0xFFFFFFFFL` or `0xFC000000L`.
- Status and error fields may be write-one-to-clear, sticky, or hardware-updated in consuming code. A field-definition error can convert a status read into a destructive write or make RAS accounting unreliable.
- This chunk opens the include guard but does not close it. It is not a standalone syntactically complete header slice.

## Unresolved Cross-Chunk References

- Lines after 2608 contain the rest of the RLC6 mid-command data group, `SDMA0_RLC6_MIDCMD_CNTL`, all of `SDMA0_RLC7`, later SDMA instances, and the closing `#endif`.
- The visible range ends mid-pattern after `SDMA0_RLC6_MIDCMD_DATA3`; `DATA4` through `DATA10` and the RLC6 mid-command control fields are outside this requested chunk.
- Absolute MMIO addresses cannot be resolved from this file alone; they require `sdma_4_4_0_offset.h`, SOC15 base tables, and the per-instance offset logic in `sdma_v4_4.c`.
- Register reset values and default programming expectations require `sdma_4_4_0_default.h` and the driver initialization paths.
- Detailed hardware semantics for reserved fields, status-clearing behavior, queue scheduling rules, and UTCL1/doorbell interactions are not documented in this chunk and must be inferred from consumers or external AMD register specifications.


### chunk_530f9989f169_0002 lines 2609-5212

# Chunk Research: chunk_530f9989f169_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 2609-5212

## Scope

This chunk is a generated AMD SDMA 4.4.0 register bitfield header segment. It contains only preprocessor constants: 2,120 `#define` entries in the requested range, split into 1,062 `__SHIFT` constants and 1,058 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs.

The range starts inside the `SDMA0_RLC6` run-list context register family, beginning at `SDMA0_RLC6_MIDCMD_DATA4`. It then covers the full `SDMA0_RLC7` context family, crosses the `// addressBlock: sdma0_sdma1dec` marker, covers broad SDMA1 engine-level register fields, and continues through `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through most of `SDMA1_RLC5`. The range ends in the middle of `SDMA1_RLC5_MIDCMD_CNTL`: only its shift constants are visible here, while the masks continue after line 5212.

## APIs And Exported Surface

The exported API is a macro namespace consumed by AMDGPU code that needs to pack, extract, compare, or update SDMA register fields. Each field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask in register-width form.

The visible context/register-channel families include:

- Tail of `SDMA0_RLC6`: `MIDCMD_DATA4` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.
- Complete `SDMA0_RLC7` ring/context controls: ring-buffer base/read/write pointers, write-pointer polling, read-pointer writeback, indirect buffer controls, skip count, context status, doorbell/status/log, watermark, doorbell offset, CSA address, preemption, dummy register, AQL control, minor pointer update, and mid-command save/restore data.
- Complete `SDMA1_GFX` and `SDMA1_PAGE` queue families, with the same ring-buffer, IB, doorbell, status, CSA, preempt, AQL, and mid-command macro pattern.
- Complete `SDMA1_RLC0` through `SDMA1_RLC4`, and most of `SDMA1_RLC5`, using the same RLC queue macro pattern.

The SDMA1 engine-level field families in this chunk cover:

- Basic firmware and public control fields: `UCODE_ADDR`, `UCODE_DATA`, `VF_ENABLE`, `CONTEXT_GROUP_BOUNDARY`, `POWER_CNTL`, `CLK_CTRL`, `CNTL`, `PROGRAM`, `ID`, and `VERSION`.
- Status and diagnostics: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `CLK_STATUS`, `ERROR_LOG`, scratch RAM address/data, public dummy registers, and RAS status.
- Memory, addressing, and translation controls: `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `HBM_PAGE_CONFIG`, physical address registers, UTCL1 control, watermarks, read/write status, invalidation, XNACK, timeout, and page registers.
- Reliability and error reporting: `CC_SDMA1_EDC_CONFIG`, `EDC_COUNTER`, `EDC_COUNTER2`, RAS status fields, and ECC/parity-style counters/status bits.
- Scheduling/performance controls: phase quantum registers, `BA_THRESHOLD`, `RD_BURST_CNTL`, `F32_CNTL`, `FREEZE`, atomic controls/preop values, relax-ordering LUT, performance counter config/result/control registers, credit control, ULV control, CE control, and F32 counter.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated hardware register map:

1. Completion of the `SDMA0_RLC6` mid-command field group that started in the previous chunk.
2. A full `SDMA0_RLC7` queue/context register block.
3. Transition to SDMA1 register decoding at `// addressBlock: sdma0_sdma1dec`.
4. SDMA1 engine-global configuration, status, power, clock, memory-translation, error, performance, and diagnostic fields.
5. SDMA1 queue/context blocks in order: `GFX`, `PAGE`, `RLC0`, `RLC1`, `RLC2`, `RLC3`, `RLC4`, and partial `RLC5`.

Runtime behavior is supplied by external AMDGPU driver code that includes this header and combines these masks/shifts with register address macros and MMIO/configuration-space access helpers.

## State And Data Model

This chunk models hardware register state indirectly. It does not allocate or mutate software state. The constants describe bit layouts for SDMA hardware and queue/context state.

Important state domains represented here include:

- Ring-buffer state: enable, size, privilege, VMID, base address, read pointer, write pointer, write-pointer polling controls, read-pointer writeback addresses, and polling addresses.
- Indirect-buffer state: enable, swap mode, command VMID, IB read pointer, offset, base address, size, sub-remaining size, and whether context switches can happen inside IB processing.
- Queue/context execution state: selected, idle, expired, exception code, context-switch ability/readiness, preempted state, preempt-disable state, skip count, and explicit preempt request bits.
- Doorbell and notification state: doorbell enable/capture, doorbell log back-end error/data, doorbell offset, write-pointer update pending/fail counts, and write-pointer poll timing.
- Mid-command/context-save state: `MIDCMD_DATA0` through `MIDCMD_DATA10` full-width payload fields plus `MIDCMD_CNTL` flags for data validity, copy mode, split state, and preemption allowance.
- Engine-level SDMA1 state: firmware microcode access, power/clock gating controls, engine status bits, address-translation/TLB state, XNACK status, error counters, RAS logging, performance counters, atomic preop values, physical address scratch fields, and memory ordering behavior.

Most data payload and pointer fields are full-width or address-aligned masks. Address-low fields commonly reserve low bits via masks such as `0xFFFFFFFC` or `0xFFFFFFE0`, so consumers must preserve alignment semantics when composing register values. Masks use `L` integer suffixes and should be applied with types wide enough for the target 32-bit register value.

## Dependencies

This chunk depends on the broader generated SDMA register header set:

- The include guard, copyright, and initial `sdma0_sdma0dec` context are outside this range.
- Register address/offset macros are not defined here; they are provided by sibling generated headers such as `sdma_4_4_0_offset.h`.
- Consumers are AMDGPU SDMA code paths that include ASIC register headers and use common register access helpers, for example golden-register setup and queue/ring programming code elsewhere under `drivers/gpu/drm/amd`.
- Hardware semantics for read-only status, write-sensitive controls, write-one-to-clear bits, firmware-owned fields, and reset behavior come from AMD SDMA specifications or driver usage patterns, not from this mask header alone.

There are no local includes, function calls, type references, or macro invocations inside the chunk.

## Risks And Review Notes

- Because this is generated hardware metadata, hand edits are high risk. A one-bit shift or mask error can corrupt ring setup, IB processing, doorbell routing, context switching, preemption, virtual-memory association, error reporting, or power/clock behavior.
- The repeated `GFX`, `PAGE`, and `RLCn` queue blocks are mechanically patterned. They are easy to audit by comparing families, but also vulnerable to generator drift where one context gets a mismatched field, mask, or alignment constraint.
- The chunk crosses from SDMA0 to SDMA1. Prefix accuracy is essential: `SDMA0_RLC7_*` and `SDMA1_RLC*_*` names have similar fields but map to different hardware instances.
- Operationally sensitive fields include `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `DOORBELL__ENABLE`, `PREEMPT__IB_PREEMPT`, power/clock control bits, UTCL1 invalidation/XNACK fields, RAS status, and performance counter controls.
- Address and pointer macros expose alignment through masks rather than explicit helper functions. Callers that shift or mask in the wrong order can silently drop low bits or program invalid addresses.
- This header only defines masks and shifts. It does not indicate access permissions, reset values, locking requirements, ordering/barrier needs, or whether firmware owns a field at a given time.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of the `SDMA0_RLC6` queue/context family, including `MIDCMD_DATA0` through `MIDCMD_DATA3` and the earlier ring/IB/status/doorbell definitions for that context.
- Next chunk: completes `SDMA1_RLC5_MIDCMD_CNTL` masks and then continues with `SDMA1_RLC6` and later SDMA1 context/register families.
- Sibling generated headers: register offsets and base-index macros for these field definitions are outside this file segment, especially in `sdma_4_4_0_offset.h`.
- External AMDGPU code: actual read/write paths must be inspected elsewhere to determine which macros are used for queue initialization, golden-register programming, debug/status reads, RAS handling, or firmware coordination.


### chunk_ad46235e14bd_0003 lines 5213-7810

# Chunk Research: chunk_ad46235e14bd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 5213-7810

## Scope

This chunk is a generated AMD SDMA 4.4.0 register bitfield header segment. It contains preprocessor constants only: hardware register fields are exposed as `__SHIFT` and `__MASK` macros. There are no C functions, structs, enums, executable statements, or local data objects in this range.

The range starts in the middle of the `SDMA1_RLC5_MIDCMD_CNTL` register definition, includes complete `SDMA1_RLC6` and `SDMA1_RLC7` queue blocks, then begins the `// addressBlock: sdma0_sdma2dec` block for the SDMA2 engine. Most of the chunk covers SDMA2 global engine control/status/translation/performance fields plus complete SDMA2 GFX, PAGE, and RLC0-RLC4 queue blocks. It ends inside `SDMA2_RLC5_RB_CNTL`, before that register's final `RB_VMID_MASK` and all subsequent RLC5 queue registers.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU and AMDKFD register programming code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

These constants are intended to be paired with register address macros from companion `*_d.h` or offset headers, plus helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, `SOC15_REG_OFFSET`, and SDMA IP-specific register access wrappers outside this file.

### SDMA1 Queue Tail

Lines 5213-5216 finish only the mask half of `SDMA1_RLC5_MIDCMD_CNTL`: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`. The corresponding shifts and register comment are immediately before this chunk.

Lines 5217-5604 define complete RLC queue field surfaces for `SDMA1_RLC6` and `SDMA1_RLC7`. Each queue block includes:

- Ring buffer control and pointer registers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer programming fields: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue execution/control fields: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, `DUMMY_REG`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

### SDMA2 Global Engine Block

Lines 5607-6430 begin `// addressBlock: sdma0_sdma2dec` and define SDMA2-wide public, control, status, address translation, performance, and diagnostic fields:

- Firmware/public register access: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VF_ENABLE`, `SDMA2_PUB_REG_TYPE0`, and `SDMA2_CONTEXT_GROUP_BOUNDARY`.
- Power and clock controls: `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_POWER_CNTL_IDLE`, `SDMA2_ULV_CNTL`, and `SDMA2_CLK_STATUS`.
- Main engine control and tuning: `SDMA2_CNTL`, `SDMA2_CHICKEN_BITS`, `SDMA2_CHICKEN_BITS_2`, `SDMA2_GB_ADDR_CONFIG`, `SDMA2_GB_ADDR_CONFIG_READ`, `SDMA2_RD_BURST_CNTL`, `SDMA2_HBM_PAGE_CONFIG`, `SDMA2_BA_THRESHOLD`, `SDMA2_RELAX_ORDERING_LUT`, `SDMA2_CRD_CNTL`, and `SDMA2_CE_CTRL`.
- Fetch/program/status surfaces: `SDMA2_RB_RPTR_FETCH_HI`, `SDMA2_RB_RPTR_FETCH`, `SDMA2_IB_OFFSET_FETCH`, `SDMA2_PROGRAM`, `SDMA2_STATUS_REG`, `SDMA2_STATUS1_REG`, `SDMA2_STATUS2_REG`, `SDMA2_STATUS3_REG`, and `SDMA2_STATUS4_REG`.
- Firmware/debug stepping and identity: `SDMA2_UCODE_CHECKSUM`, `SDMA2_F32_CNTL`, `SDMA2_FREEZE`, `SDMA2_PHASE0_QUANTUM`, `SDMA2_PHASE1_QUANTUM`, `SDMA2_PHASE2_QUANTUM`, `SDMA2_ID`, `SDMA2_VERSION`, and `SDMA2_F32_COUNTER`.
- Error detection, atomics, and RAS: `CC_SDMA2_EDC_CONFIG`, `SDMA2_EDC_COUNTER`, `SDMA2_EDC_COUNTER2`, `SDMA2_ERROR_LOG`, `SDMA2_ATOMIC_CNTL`, `SDMA2_ATOMIC_PREOP_LO`, `SDMA2_ATOMIC_PREOP_HI`, and `SDMA2_RAS_STATUS`.
- UTCL1 translation/cache/fault fields: `SDMA2_UTCL1_CNTL`, `SDMA2_UTCL1_WATERMK`, `SDMA2_UTCL1_RD_STATUS`, `SDMA2_UTCL1_WR_STATUS`, `SDMA2_UTCL1_INV0`, `SDMA2_UTCL1_INV1`, `SDMA2_UTCL1_INV2`, `SDMA2_UTCL1_RD_XNACK0`, `SDMA2_UTCL1_RD_XNACK1`, `SDMA2_UTCL1_WR_XNACK0`, `SDMA2_UTCL1_WR_XNACK1`, `SDMA2_UTCL1_TIMEOUT`, and `SDMA2_UTCL1_PAGE`.
- Address/error scratch and performance monitoring: `SDMA2_PHYSICAL_ADDR_LO`, `SDMA2_PHYSICAL_ADDR_HI`, `SDMA2_EA_DBIT_ADDR_DATA`, `SDMA2_EA_DBIT_ADDR_INDEX`, `SDMA2_SCRATCH_RAM_DATA`, `SDMA2_SCRATCH_RAM_ADDR`, `SDMA2_PERFCNT_PERFCOUNTER0_CFG`, `SDMA2_PERFCNT_PERFCOUNTER1_CFG`, `SDMA2_PERFCNT_PERFCOUNTER_RSLT_CNTL`, `SDMA2_PERFCNT_MISC_CNTL`, `SDMA2_PERFCNT_PERFCOUNTER_LO`, and `SDMA2_PERFCNT_PERFCOUNTER_HI`.
- Dummy/register typing placeholders: `SDMA2_PUB_DUMMY_REG0` through `SDMA2_PUB_DUMMY_REG3` and `SDMA2_PUB_REG_TYPE0`.

### SDMA2 Queue Blocks

Lines 6432-7794 define complete queue field surfaces for `SDMA2_GFX`, `SDMA2_PAGE`, and `SDMA2_RLC0` through `SDMA2_RLC4`. These blocks repeat the same core structure as the SDMA1 RLC queues:

- Ring buffer setup, pointer tracking, pointer writeback, and pointer polling fields.
- Indirect-buffer enable, swap, VMID, base, size, and offset fields.
- Queue status, doorbell, doorbell log, watermark, doorbell offset, and CSA address fields.
- Preemption, AQL packet control, minor pointer update, and mid-command save/restore fields.

`SDMA2_GFX` has one extra `SDMA2_GFX_CONTEXT_CNTL__RESUME_CTX` field that is not present in the PAGE or RLC queue blocks in this chunk.

Lines 7795-7810 begin `SDMA2_RLC5_RB_CNTL` and include all shifts plus masks through `RB_PRIV_MASK`. The final `RB_VMID_MASK` and the rest of the RLC5 queue block are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header only makes constants available to C translation units.

The implied driver control flow is external:

- Initialization and resume paths program SDMA2 global control, clock, power, golden/tuning, and queue registers using these field masks.
- Queue setup paths pack ring and indirect-buffer base addresses, pointer writeback addresses, VMIDs, privilege bits, AQL settings, and doorbell offsets.
- Runtime interrupt, hang detection, reset, preemption, RAS, debug, and virtualization paths read status/error registers and decode fields with these masks.
- Translation/cache maintenance paths use UTCL1 invalidation, XNACK, page, physical address, timeout, and watermark fields.

## State And Data Effects

This chunk does not mutate software or hardware state directly. It defines numeric constants that describe bit positions in memory-mapped SDMA registers.

The hardware state represented here includes:

- SDMA2 engine enablement, trap/interrupt policy, UTC L1 behavior, semaphore wait handling, data/fence swap policy, mid-command preemption, page interrupt behavior, auto context switching, frozen/IB-preempt interrupt behavior, and client/channel selection.
- Power and clock state such as power-gating requests/status, memory power modes, clock delays, soft override bits, idle counters, and ULV controls.
- Ring buffer and indirect-buffer state for SDMA1 RLC6/RLC7 plus SDMA2 GFX/PAGE/RLC0-RLC5, including base addresses, read/write pointer offsets, writeback memory addresses, polling configuration, VMID, privilege, endian/swap behavior, and IB size/offset.
- Queue execution and scheduler state: selected/idle/expired/exception, context-switch ability/readiness, preempted/preempt-disable, write-pointer update failures, watermarks, skip counts, context save area addresses, AQL packet metadata, minor pointer update enablement, and mid-command data snapshots.
- Translation/cache/fault state in UTCL1, including redo behavior, request/response watermarks, invalidation vectors, page attributes, read/write XNACK addresses and VMIDs, retry/fault indicators, and timeout diagnostics.
- Error, RAS, and performance state, including EDC counters, atomic pre-operation data, physical address validity, double-bit error address selection, perfcounter configuration/results, RAS SRAM/ECC state, firmware checksum, and F32 debug stepping.

## Dependencies

This file segment depends on the broader generated AMD register header set:

- Register address macros are not defined here. Consumers need the matching SDMA 4.4.0 register offset/address headers, such as the paired `sdma_4_4_0_d.h`-style definitions in the same generated family.
- Engine instance address translation is outside this header. In this tree, SDMA2 register base handling appears in SDMA-related initialization and access code such as `amdgpu/sdma_v4_4.c` and register init files that populate `adev->reg_offset[SDMA2_HWIP]`.
- Call sites normally use AMDGPU register helper macros to apply these shifts and masks rather than open-coding shifts.
- Similar macro names exist in other generated SDMA headers for different IP versions or packaging layouts, including `sdma2/sdma2_4_2_2_sh_mask.h` and GC-combined headers. The active ASIC/IP version must select the matching generated header because field layouts can differ.

No Linux kernel functions, types, locks, or module symbols are introduced by this chunk itself.

## Risks And Invariants

- The chunk boundaries split register definitions. `SDMA1_RLC5_MIDCMD_CNTL` begins before line 5213, and `SDMA2_RLC5_RB_CNTL` continues after line 7810. Any merged report or generated documentation must stitch those definitions across chunks.
- Shift/mask pairs are hardware ABI data. A wrong bit constant can program unrelated fields and cause DMA queue hangs, incorrect VMID/privilege selection, missed interrupts, interrupt storms, bad pointer writeback, memory faults, RAS misreporting, or data corruption.
- Repeated queue blocks are intentionally repetitive. Mechanical deduplication would be risky because queue-specific differences exist, such as the `SDMA2_GFX_CONTEXT_CNTL__RESUME_CTX` field and the split/partial boundary blocks.
- Address fields encode alignment in their low bits. Several low address fields start at bit 2, `IB_BASE_LO` fields start at bit 5, and high address masks vary between full-width and reduced-width forms. Callers must preserve those alignment contracts.
- VMID and privilege fields in `RB_CNTL` and `IB_CNTL` are security-sensitive for GPU virtual memory isolation and virtualization.
- Doorbell, write-pointer polling, and read-pointer writeback fields must be coherent with queue memory allocation, CPU-visible writeback buffers, and endian/swap settings.
- UTCL1 invalidation and XNACK fields affect GPUVM correctness. Misdecoding or misprogramming them can invalidate the wrong VMID/range or hide real page faults.
- Power/clock and relaxed-ordering controls are ordering- and timing-sensitive. Incorrect use can create subtle failures even when queue programming appears valid.
- Some registers expose broad `RESERVED`, `DUMMY`, or whole-word `DATA` fields. These should not be treated as permission to alter reserved hardware bits outside known programming sequences.
- Numeric masks use an `L` suffix and represent 32-bit register fields. Consumers should continue using normal kernel unsigned register helpers to avoid width/sign surprises.

## Unresolved Cross-Chunk References

- `SDMA1_RLC5_MIDCMD_CNTL__DATA_VALID__SHIFT`, `COPY_MODE__SHIFT`, `SPLIT_STATE__SHIFT`, and `ALLOW_PREEMPT__SHIFT` are immediately before this chunk at lines 5209-5212.
- `SDMA2_RLC5_RB_CNTL__RB_VMID_MASK` is immediately after this chunk at line 7811, followed by the rest of the `SDMA2_RLC5` queue block.
- Earlier SDMA0 and SDMA1 register blocks, including the start of `SDMA1_RLC5`, are outside this range and are needed to understand the full SDMA 4.4.0 header structure.
- Later SDMA2 RLC5-RLC7 queue definitions, header epilogue, and any remaining generated macros are outside this range.
- Register address definitions, instance maps, reset values, access permissions, and the generator/database that produced these masks are not present in this chunk.
- Actual programming sequences, synchronization, polling loops, reset ordering, interrupt routing, and hang recovery behavior live in AMDGPU/AMDKFD source files that include this header.


### chunk_ad2a8813e409_0004 lines 7811-10413

# Chunk Research: chunk_ad2a8813e409_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 7811-10413

## Scope

This chunk is a generated C preprocessor bitfield header slice for AMD SDMA 4.4.0 registers. It contains no functions, structs, enums, executable statements, or include directives; its exported surface is `#define` constants for register field shifts and masks.

The range starts in the final mask line of `SDMA2_RLC5_RB_CNTL`, then covers the remainder of the `SDMA2_RLC5` RLC queue register group, complete `SDMA2_RLC6` and `SDMA2_RLC7` queue groups, and the start of the `sdma0_sdma3dec` address block. Inside the `SDMA3` block it covers global engine controls/status fields, UTCL1/invalidation/XNACK fields, performance/RAS/clock fields, full `GFX` and `PAGE` queue groups, full `RLC0` through `RLC3` queue groups, and the beginning of `SDMA3_RLC4`. The chunk ends after the shift definitions for `SDMA3_RLC4_RB_WPTR_POLL_CNTL`; that register's mask definitions continue after this range.

The chunk contains 2,120 visible `#define` lines: 435 with `SDMA2_RLC*` prefixes, 1,683 with `SDMA3_*` prefixes, and 2 with `CC_SDMA3_*` prefixes.

## APIs And Data Defined

- The public API is macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these names through AMDGPU register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_FIELD`, or equivalent token-pasting helpers.
- `SDMA2_RLC5`, `SDMA2_RLC6`, and `SDMA2_RLC7` define replicated RLC queue bitfields for ring buffer control, base addresses, read/write pointers, write-pointer polling, read-pointer writeback, indirect-buffer control and base/size, skip counts, context status, doorbell state/logging/offset, watermark limits, CSA addresses, IB sub-remaining, preemption, dummy registers, AQL control, minor pointer updates, and mid-command data/control.
- The `SDMA3` engine-wide fields cover firmware microcode access (`UCODE_ADDR`, `UCODE_DATA`), VF enable, public register typing, context boundary, power and clock controls, command/control bits, chicken bits, GPU memory address layout, read-pointer and IB fetch offsets, program stream, status registers, burst/HBM/F32/freeze/quantum settings, EDC counters, atomic controls, UTCL1 control/watermark/status, invalidation and XNACK capture, page behavior, relaxed ordering, physical address, error logging, dummy registers, performance counter configuration/results, credit control, ULV state, scratch RAM, CE control, RAS status, and clock status.
- `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0` through `SDMA3_RLC3` repeat the same queue schema seen in `SDMA2_RLC*`: `RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, polling, IB control/base/size, context status, doorbell, status, watermark, CSA, preempt, AQL, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `SDMA3_RLC4` is only partially visible in this chunk. The chunk includes `RB_CNTL`, base and pointer fields, and the shift side of `RB_WPTR_POLL_CNTL`; the matching polling masks and subsequent RLC4 registers are outside the range.
- Common field semantics are repeated across queue instances: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_*`, `RB_PRIV`, `RB_VMID`, `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_*`, `PREEMPTED`, `DOORBELL` `ENABLE`/`CAPTURED`, `WPTR_UPDATE_*`, `RD_OUTSTANDING`, `WR_OUTSTANDING`, `AQL_ENABLE`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and mid-command `DATA_VALID`/`COPY_MODE`/`SPLIT_STATE`/`ALLOW_PREEMPT`.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly by controlling how driver code packs and unpacks MMIO register fields during SDMA initialization, queue setup, command submission, interrupt/RAS handling, polling, preemption, and diagnostics.

The typical consuming flow is:

1. A C source includes `sdma/sdma_4_4_0_offset.h` and this `sdma/sdma_4_4_0_sh_mask.h` header.
2. Register access helpers receive a register symbol and field symbol, then paste tokens to find the corresponding offset, mask, and shift macros.
3. The helper clears the masked field, shifts the new value by `__SHIFT`, applies `MASK`, and writes the resulting value to the register offset, or reads a register and extracts a masked field.
4. Queue setup code programs the ring base, write/read pointers, polling addresses, doorbell offset, IB settings, VMID, and status/preemption fields for the selected SDMA instance and queue.

For this chunk, queue-oriented control is represented by repeated `GFX`, `PAGE`, and `RLCn` register groups, while engine-wide control is represented by `SDMA3_CNTL`, `POWER_CNTL`, `CLK_CTRL`, `STATUS*_REG`, `UTCL1_*`, `PERFCNT_*`, and `RAS_STATUS` fields.

## State And Data Effects

- The chunk itself has no mutable state. Its constants are compile-time data used to construct hardware register values.
- Consumer writes using these fields can mutate SDMA engine power/clock state, trap and interrupt enables, data/fence swap behavior, mid-command preemption behavior, automatic context switching, queue enablement, ring size, queue privilege/VMID, read-pointer writeback behavior, doorbell state, IB execution state, AQL mode, and preemption state.
- Consumer reads using these fields can observe SDMA queue and engine state such as idle/full/empty conditions, packet readiness, semaphore stalls, context emptiness, UTCL1 FIFO fullness/emptiness, page faults/null pages, XNACK addresses/vectors, active queue IDs, RAS/ECC/NACK error status, clock status, and performance counter values.
- Several fields encode split 64-bit or aligned addresses. Examples include ring bases, IB bases, read-pointer writeback addresses, write-pointer poll addresses, CSA addresses, physical addresses, invalidation addresses, and XNACK addresses. Low-address alignment is represented by shifts such as `0x2`, `0x5`, or masks with low bits clear.
- Repeated queue groups are separate hardware state namespaces despite having identical field layouts. `SDMA3_GFX_RB_CNTL__RB_ENABLE_MASK` and `SDMA3_RLC0_RB_CNTL__RB_ENABLE_MASK` share values but apply to different registers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes this header together with `sdma/sdma_4_4_0_offset.h`.
- The matching offset header supplies the register address macros, while this file supplies the field packing/unpacking constants. Both halves are needed for symbolic register access.
- The macros depend on AMDGPU/SOC15 helper conventions from headers such as `soc15.h` and AMD register access helpers that paste register and field names into `__SHIFT` and `_MASK` symbols.
- RAS-related fields in this chunk are tied to AMDGPU RAS tables and helpers; for example `EDC_COUNTER`, `EDC_COUNTER2`, and `RAS_STATUS` fields are interpreted by RAS reporting code.
- The values are generated hardware contracts for SDMA 4.4.0. Closely related generated headers under `asic_reg/sdma2`, `asic_reg/sdma3`, and `asic_reg/gc` contain similar or duplicated field definitions for related IP blocks, but consumers of this combined SDMA 4.4.0 header require these exact macro names.

## Risks And Invariants

- Numeric mask/shift fidelity is the central invariant. A wrong shift or mask can silently write the wrong hardware bits while compiling cleanly.
- Register-field name fidelity is also an ABI-like requirement inside the driver. Token-pasting helpers will fail to compile if a macro is renamed, and may target the wrong field if a repeated queue prefix is copied incorrectly.
- The range has incomplete boundary registers. `SDMA2_RLC5_RB_CNTL` begins before line 7811, and `SDMA3_RLC4_RB_WPTR_POLL_CNTL` continues after line 10413. Chunk-local completeness checks must account for these cross-chunk continuations.
- Many fields are replicated across `SDMA2_RLC5-7`, `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0-4`. Duplicate masks are expected and are not evidence of accidental duplication.
- Reserved fields and status/control mixtures require care in consumers. Some registers include control bits, read-only status bits, interrupt clear bits, or reserved regions; blindly writing whole-register constants can disturb unrelated hardware state.
- Address fields have alignment encoded in masks. Consumers must not pre-shift or post-shift inconsistently with these macros, especially for low-address fields that start at bit 2 or bit 5.
- VMID, privilege, doorbell, polling, and preemption fields are security- and isolation-sensitive. Incorrect values can route commands to the wrong VM context, expose queues to the wrong privilege level, lose interrupts, or break preemption.
- Generated formatting is part of maintainability. Manual edits risk diverging from the ASIC register database and from sibling offset/mask headers.

## Unresolved Cross-Chunk References

- Lines before 7811 contain the beginning of `SDMA2_RLC5_RB_CNTL`, including its shift definitions and earlier masks. This chunk only sees the final `RB_VMID_MASK` line.
- Lines after 10413 contain the `SDMA3_RLC4_RB_WPTR_POLL_CNTL` mask definitions and the remainder of `SDMA3_RLC4`, likely followed by later RLC queue groups and the rest of the header.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `sdma_4_4_0_offset.h`, SOC15 base tables, and SDMA instance offset logic.
- The actual programming sequences for queue setup, doorbells, polling, preemption, RAS handling, and UTCL1 fault/XNACK handling are outside this header, primarily in SDMA v4.4 AMDGPU implementation code and shared register helper macros.
- The generator source or hardware register database for SDMA 4.4.0 is not visible in this chunk, so field reset values, access permissions, and reserved-bit write requirements cannot be verified here.


### chunk_c26ade21a461_0005 lines 10414-13013

# Chunk Research: chunk_c26ade21a461_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 10414-13013

## Scope

This chunk is a generated AMD SDMA 4.4.0 register shift/mask header segment. It contains only C preprocessor macros for register bit fields: `__SHIFT` constants and matching `__MASK` constants. There are no functions, structs, enums, includes, runtime branches, or local storage definitions in this range.

The range starts inside the `SDMA3_RLC4_RB_WPTR_POLL_CNTL` field list, then finishes the `SDMA3_RLC4` queue context. It covers complete `SDMA3_RLC5`, `SDMA3_RLC6`, and `SDMA3_RLC7` queue-context field groups, begins the `sdma0_sdma4dec` address block for `SDMA4`, covers global/control/status/UTCL1/performance/RAS fields, covers complete `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC0`, `SDMA4_RLC1`, and `SDMA4_RLC2` queue-context field groups, and ends inside the early `SDMA4_RLC3` queue-context fields.

## APIs and Definitions

The API surface is the exported macro names used by AMDGPU register-programming code to compose, mask, and decode SDMA register values. Each field generally appears as a pair:

- `REG__FIELD__SHIFT`: the least-significant bit position for the field.
- `REG__FIELD_MASK`: the bit mask for the field.

Major visible macro families:

- `SDMA3_RLC4` tail fields: read-pointer writeback address, indirect-buffer control/base/size/offset, skip count, context status, doorbell/status/logging, watermark, context-save address, preempt, AQL, minor pointer update, and mid-command data/control fields.
- Complete `SDMA3_RLC5`, `SDMA3_RLC6`, and `SDMA3_RLC7` contexts: ring-buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, IB control and addressing, context status, doorbell, watermarks, CSA, AQL, minor pointer update, and mid-command capture/control registers.
- `SDMA4` public/global registers: microcode address/data, VF enable, public register type flags, context-group boundary, power and clock controls, global `SDMA4_CNTL`, chicken bits, global memory address configuration, fetched RPTR/IB offsets, program stream, status registers, burst/page/F32/freeze controls, phase quantum registers, EDC counters, atomics, physical address, error log, public dummy registers, scratch RAM, copy-engine control, RAS, and clock status.
- `SDMA4_UTCL1` fields: control and watermarks, read/write status bitmaps, invalidation controls, XNACK read/write metadata, timeout, and page controls.
- `SDMA4_PERFCNT` fields: two performance counter config registers, result control, misc command control, and low/high result registers.
- Complete `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC0`, `SDMA4_RLC1`, and `SDMA4_RLC2` contexts using the same queue-context template as the RLC contexts: RB, IB, context status, doorbell, watermark, CSA, preempt, AQL, minor pointer, and mid-command fields.
- Partial `SDMA4_RLC3` context through `SDMA4_RLC3_IB_CNTL`.

Several field layouts repeat exactly across queue contexts. For example, `*_RB_CNTL` consistently defines `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, read-pointer writeback enable/swap/timer, `RB_PRIV`, and `RB_VMID`; `*_IB_CNTL` consistently defines `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, and `CMD_VMID`; `*_CONTEXT_STATUS` consistently exposes selected/idle/expired/exception/context-switch/preempt bits.

## Control Flow

There is no executable control flow in this chunk. Control decisions happen in consuming driver code that selects a register macro at compile time and then uses register-access helpers or field-preparation macros to read, update, or test hardware state.

The only ordering visible here is generated register-layout ordering. It groups related fields by register comment and by hardware context, but this ordering does not imply execution sequencing by itself.

## State and Data Effects

The chunk describes hardware state but does not mutate it:

- Ring-buffer state: base addresses, read/write pointers, write-pointer polling controls, read-pointer writeback address, and AQL packet stepping.
- IB state: enable/swap controls, current IB read pointer/offset, base address, size, and remaining sub-IB size.
- Scheduling/context state: selected/idle/expired/exception, context-switch eligibility/readiness, preempted/preempt-disabled flags, preempt request, skip count, mid-command capture registers, and mid-command control.
- Doorbell state: enable/captured bits, doorbell offset, doorbell log data and bus-error flags.
- Global SDMA4 state: microcode access, power/clock gating, traps/interrupt enables, automatic context switch, memory/burst/chicken controls, EDC/RAS/error reporting, UTCL1 translation/cache status, atomics, performance counters, scratch RAM, and ULV/power-idle controls.

The macros are compile-time constants. Runtime side effects occur only when external code uses them to construct MMIO writes or decode MMIO reads.

## Dependencies

This header relies on the generated AMD ASIC register naming contract:

- Callers need this mask/shift header together with the matching SDMA 4.4.0 register-offset header so that a register address and its field layout are paired correctly.
- Consuming code typically combines these constants with AMDGPU register helpers and field helpers such as shifting, masking, `REG_SET_FIELD`-style update macros, or direct bit tests.
- The macro names encode hardware blocks and contexts (`SDMA3_RLC*`, `SDMA4_GFX`, `SDMA4_PAGE`, `SDMA4_RLC*`); external queue setup, interrupt, power-management, virtualization, RAS, and performance-monitoring code determines which contexts are valid for a given ASIC configuration.
- Field semantics such as legal enumerated values, reset values, write-one-to-clear behavior, and required programming order are not encoded here; they must come from adjacent driver code, generated register databases, or hardware documentation.

## Risks and Invariants

- The file is generated hardware-description data. Manual edits are high risk because a one-bit shift or mask drift can silently write the wrong SDMA control bit or misdecode a status bit.
- Repeated queue-context layouts are an important invariant. `GFX`, `PAGE`, and `RLC0` through `RLC2` share field positions with the earlier `SDMA3_RLC5` through `RLC7` groups; inconsistent edits across one context would be suspicious unless backed by hardware documentation.
- Address and pointer fields have alignment constraints encoded in masks: many low-address fields start at bit 2 or bit 5, and high parts often use full 32-bit masks or 24-bit masks. Treating them as arbitrary unaligned byte addresses would be wrong.
- Several status fields are multi-bit values rather than booleans, including `EXCEPTION`, XNACK/status fields, queue IDs, performance selector ranges, and EDC counters. Callers must mask and shift instead of testing the whole mask as a single flag when the field is encoded.
- Reserved fields are present in global/control registers. Consumers should preserve reserved bits unless the surrounding driver intentionally writes known values.
- The chunk boundaries are not semantically closed: the first visible lines are masks for a register whose comment and shifts begin before line 10414, and the final visible lines are the start of `SDMA4_RLC3_IB_CNTL` with subsequent `RLC3` fields outside the chunk.

## Unresolved Cross-Chunk References

- Prior chunk: the start of `SDMA3_RLC4_RB_WPTR_POLL_CNTL`, including its register comment and shift definitions, plus earlier `SDMA3_RLC4` ring-buffer fields.
- Next chunk: the remainder of `SDMA4_RLC3` after `IB_CNTL` and likely later `SDMA4_RLC*` contexts or trailing SDMA4 register families.
- Matching offset definitions are outside this file range; without them this chunk supplies field layouts but not MMIO register addresses.
- Consuming AMDGPU code that programs queues, doorbells, UTCL1, power gating, RAS, and performance counters is outside this header chunk, so actual read/write ordering and synchronization requirements remain unresolved here.
- The generator or authoritative register database for `sdma_4_4_0_sh_mask.h` is not visible in the requested range.


### chunk_93cc0e31a0cd_0006 lines 13014-13922

# Chunk Research: chunk_93cc0e31a0cd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`  
Line range: 13014-13922

## Scope

This chunk is the final portion of a generated AMD SDMA 4.4.0 shift/mask header. It contains preprocessor constants for SDMA instance 4's RLC queue register fields. The chunk starts in the middle of the `SDMA4_RLC3` register group, then defines complete repeated groups for `SDMA4_RLC4`, `SDMA4_RLC5`, `SDMA4_RLC6`, and `SDMA4_RLC7`, and ends the header guard with `#endif`.

The file exports no C functions, structs, or runtime objects. Its API surface is a macro namespace: each register field has a `__SHIFT` constant and a matching `__MASK` constant intended to be combined with address macros from the paired offset header.

## API Surface

The visible public macros follow the generated pattern:

- `SDMA4_RLC<N>_<REGISTER>__<FIELD>__SHIFT`
- `SDMA4_RLC<N>_<REGISTER>__<FIELD>_MASK`

Visible RLC queues:

- `SDMA4_RLC3`: partial group only. This chunk begins at `IB_RPTR`; the preceding chunk contains `RB_CNTL`, ring base/pointer registers, write-pointer polling control, read-pointer writeback address fields, and `IB_CNTL`.
- `SDMA4_RLC4` through `SDMA4_RLC7`: complete visible groups with the same register-field layout.

Major register families in this chunk:

- Ring buffer setup and pointers for complete groups: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Ring pointer polling/writeback: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer control/state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, `PREEMPT`.
- Queue context/status: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `WATERMARK`, `MINOR_PTR_UPDATE`.
- Doorbell interface: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Context save area and scratch/debug state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`.
- AQL and mid-command state: `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `MIDCMD_CNTL`.

The constants are pure compile-time data. Consumers normally include this file with `sdma_4_4_0_offset.h`; in this repository snapshot `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes both headers.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is limited to the file-level include guard that was opened near the top of the file and closed by this chunk's final `#endif`.

Operationally, the macros support driver control flow elsewhere:

- Ring setup code can set enable, size, VMID, privilege, swap, and read-pointer writeback timer fields through `RB_CNTL`.
- Pointer management can read or write low/high read/write pointer offsets and configure polling through `RB_WPTR_POLL_CNTL`.
- IB execution paths can enable indirect buffers, select command VMID, track current IB offset/base/size, and request IB preemption.
- Scheduling/preemption paths can inspect `CONTEXT_STATUS` bits such as selected, idle, expired, exception, context-switch able/ready, preempted, and preempt-disable.
- Doorbell handling can enable doorbells, detect captured doorbells, inspect logging state, and apply doorbell offset fields.
- Mid-command restore/resume paths can use `MIDCMD_DATA*` and `MIDCMD_CNTL` to expose command-split state and whether preemption is allowed.

## State

The chunk models hardware register bit state rather than C-owned state. Important state categories include:

- Ring state: enable bit, ring size field, ring VMID field, privilege bit, endian/swap controls, ring base address fields, and low/high read/write pointer fields.
- Polling/writeback state: polling enable, swap enable, F32 poll enable, polling frequency, idle poll count, writeback address fields, and read-pointer writeback idle bit.
- IB state: enable/swap/switch-inside-IB controls, command VMID, current IB read pointer, offset, base address, size, remaining sub-IB size, and one-bit IB preempt request.
- Context state: selected/idle/expired/status exception flags and context-switch/preemption readiness flags.
- Doorbell state: enable, captured flag, doorbell offset, logged backend error, and logged doorbell data.
- Resource/accounting state: skip count, read/write outstanding watermarks, AQL packet sizing, packet step, and minor pointer update enable.
- Mid-command state: eleven 32-bit data registers plus control bits for data-valid, copy-mode, split-state, and allow-preempt.

Most masks are full 32-bit or aligned subfields. Address-related low-word fields often mask off alignment bits, for example low addresses using `0xFFFFFFFCL` or IB base low using `0xFFFFFFE0L`; offset fields commonly start at bit 2. This alignment is part of the hardware ABI and must match the paired register address definitions.

## Dependencies

Direct dependencies visible from this chunk are preprocessor-only:

- The header guard `_sdma_4_4_0_SH_MASK_HEADER` is opened outside the chunk and closed here.
- The register addresses are not defined in this file; they are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`.
- The generated names are consumed by SDMA 4.4 driver code through the include in `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`.
- The naming and field layout mirror adjacent SDMA instances and RLC queues in this same generated header. `SDMA4_RLC4` through `SDMA4_RLC7` repeat the same shape as earlier `RLC0` through `RLC3` blocks.

There are no local includes, typedefs, enum dependencies, helper macros, or C library dependencies in this line range.

## Risks

- Because this is generated hardware ABI data, any typo in a mask or shift can silently program or decode the wrong hardware bit. The most sensitive fields are address masks, VMID fields, enable bits, and preemption/status bits.
- The chunk starts midway through `SDMA4_RLC3`; a reviewer looking only at this chunk could miss that `SDMA4_RLC3` ring setup and `IB_CNTL` masks are defined immediately before line 13014.
- The repeated RLC4-RLC7 blocks invite copy/paste or generator drift risk. All four complete groups in this chunk appear structurally identical, so a single bad template field would affect multiple queues.
- Some fields are multi-bit status fields rather than booleans, especially `CONTEXT_STATUS__EXCEPTION_MASK` and `MIDCMD_CNTL__SPLIT_STATE_MASK`; treating them as one-bit flags in consumers would be incorrect.
- These macros have no type checking. Callers must apply shifts/masks consistently and pair them with the matching `regSDMA4_RLC*` offset macros from the corresponding offset header.
- The final `#endif` means this chunk owns the syntactic close of the entire header. A merge conflict or truncation at the end of this file would break all consumers of `sdma_4_4_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- Earlier chunks define the file license, header guard opening, and all SDMA0-SDMA3 blocks plus the beginning of SDMA4. This chunk alone cannot establish the full file scope.
- The `SDMA4_RLC3` group is split across chunks. Lines before 13014 define `SDMA4_RLC3_RB_CNTL`, ring base/pointer, write-pointer polling, read-pointer address, and `IB_CNTL` macros; this chunk continues with `IB_RPTR` through `MIDCMD_CNTL`.
- Earlier `SDMA4_RLC0` through `SDMA4_RLC2` groups are required to verify whether all SDMA4 RLC queues have identical field layouts.
- The paired offset header is outside this chunk. It is needed to map these shift/mask field constants to concrete register addresses such as `regSDMA4_RLC<N>_*`.
- The runtime semantics of how these masks are used live outside this header, primarily in SDMA 4.4 driver code and any shared AMD register-access helper macros.

