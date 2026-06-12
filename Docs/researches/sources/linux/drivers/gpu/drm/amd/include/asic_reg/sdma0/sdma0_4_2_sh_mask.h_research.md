# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2de0180f1dfa_0001: lines 1-2561
- chunk_25700c578c56_0002: lines 2562-2992

## Synthesized Findings

### chunk_2de0180f1dfa_0001 lines 1-2561

# Chunk Research: chunk_2de0180f1dfa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`
Line range: 1-2561

## Scope

This chunk is the opening 1-2561 line range of a generated AMDGPU SDMA0 4.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_sdma0_4_2_0_SH_MASK_HEADER` include guard, declares the `sdma0_sdma0dec` address block, and then defines C preprocessor constants for SDMA0 register fields.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, loops, branches, or executable statements. The visible register coverage starts at microcode, VM, virtualization, context-register type maps, public-register type maps, power/clock/control/status, UTCL1, error/performance/ULV fields, then proceeds through the GFX queue, PAGE queue, and repeated RLC queue definitions from RLC0 through the beginning of RLC5. The requested range ends inside the `SDMA0_RLC5_DUMMY_REG` definition: line 2561 contains only `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT`, while the matching mask and the rest of RLC5 are outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the least-significant bit for a register field. `_MASK` constants define the 32-bit field mask, normally with an `L` suffix.
- This requested range has 2,126 `#define` lines: 1 include-guard macro, 1,063 shift macros, and 1,062 mask macros. The shift/mask count is uneven because the chunk ends before `SDMA0_RLC5_DUMMY_REG__DUMMY_MASK`.
- The macros are compile-time hardware-register metadata, typically consumed by AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct bit composition, and direct mask tests.

Major visible macro groups include:

- SDMA microcode and VM control: `SDMA0_UCODE_ADDR`, `SDMA0_UCODE_DATA`, `SDMA0_VM_CNTL`, `SDMA0_VM_CTX_LO`, `SDMA0_VM_CTX_HI`, `SDMA0_VM_CTX_CNTL`, active VF/PF fields, virtual reset request, and VF enable.
- Context and public register classification maps: `SDMA0_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA0_PUB_REG_TYPE0` through `TYPE3`. These define bitmaps of which named SDMA registers belong to context/public register groups.
- Global SDMA controls: MMHUB unit ID, power control, clock control, SDMA control, chicken bits, GB address configuration, read-burst control, F32 halt/step, freeze/preempt, scheduling quantum, power-gating FSM access, EDC/ECC counters, atomic controls, and public dummy/perf registers.
- Status and diagnostics: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `ERROR_LOG`, EDC counter bits, GPU IOV violation log fields, UTCL1 read/write status, timeout, page, XNACK, invalidation, and ULV status.
- Queue programming fields for the GFX queue and PAGE queue: ring buffer control/base/read pointer/write pointer/polling, indirect-buffer control/base/size/offset/read pointer, skip counts, context status, doorbell enable/capture/log/offset, CSA addresses, preempt controls, AQL controls, minor pointer updates, and mid-command save/restore data.
- Repeated RLC queue families: the chunk fully covers RLC0, RLC1, RLC2, RLC3, and RLC4 queue field layouts, and partially covers RLC5 up to `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. Its effect on driver behavior is indirect:

1. A version-specific AMDGPU SDMA implementation includes a matching generated offset header and shift/mask header.
2. The driver reads or composes a 32-bit register value.
3. Helper macros or hand-written expressions use these `__SHIFT` and `_MASK` values to insert, clear, test, or extract fields.
4. The resulting values are written to SDMA MMIO registers or stored in queue descriptor structures that firmware/hardware later consumes.

Representative consumers in the tree show this pattern. `sdma_v5_2.c` composes an RLC ring-buffer control value with `SDMA0_RLC0_RB_CNTL__RB_SIZE__SHIFT`, `RPTR_WRITEBACK_ENABLE__SHIFT`, `RPTR_WRITEBACK_TIMER__SHIFT`, and `RB_PRIV__SHIFT`; the same file tests and updates `SDMA0_POWER_CNTL__MEM_POWER_OVERRIDE_MASK`. KFD MQD managers for several IP generations compose SDMA RLC queue controls using the same RLC0 field names.

Because these definitions are generated constants, a control-flow bug would not appear here as a bad branch. It would appear later as an incorrect MMIO update, queue descriptor bit, polling condition, or power-management decision.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes itself.
- The constants define how mutable SDMA hardware state is encoded in 32-bit registers.
- State represented by the visible fields includes firmware microcode access, VM context selection, virtualization/VF state, context-save classification, SDMA power and clock gating, ring-buffer enablement and sizing, read/write pointer writeback, doorbell routing, indirect-buffer execution, preemption, queue context status, AQL packet handling, UTCL1 invalidation/XNACK/page-fault status, ECC/EDC counters, atomic preop data, performance counters, and low-voltage state.
- Many address fields deliberately mask off low alignment bits. Examples include low address fields with shifts of 2 or 5, such as `SDMA0_VM_CTX_LO__ADDR`, queue RPTR writeback low addresses, CSA low addresses, doorbell offsets, and IB base-low fields. Consumers must pass correctly aligned addresses before shifting/masking.
- The repeated GFX/PAGE/RLC queue families share a common field shape. That regularity is an implicit ABI between register-generation data, driver setup code, KFD queue descriptors, firmware expectations, and the hardware queue scheduler.

## Dependencies

- The matching offset header is expected to provide `mmSDMA0_*` register offsets for the same register names. This file only defines field layout, not register addresses.
- AMDGPU register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET` depend on the naming convention and numeric values in this header.
- Queue setup code depends on these fields when programming SDMA ring buffers, writeback addresses, doorbells, VMIDs, IB controls, and preemption controls.
- KFD MQD setup depends on the RLC queue field layout for compute/user queues exposed through SDMA.
- Power-management code depends on `SDMA0_POWER_CNTL`, `SDMA_POWER_GATING`, `SDMA_PGFSM_*`, `SDMA0_CLK_CTRL`, and `SDMA0_ULV_CNTL` fields to safely override or observe SDMA memory/power states.
- Diagnostic, reset, and error-handling code depends on status/error fields such as `SDMA0_STATUS_REG`, `SDMA0_UTCL1_*`, `SDMA0_ERROR_LOG`, `SDMA0_GPU_IOV_VIOLATION_LOG`, and EDC/ECC counter fields.
- This header also has naming and value relationships with other generated ASIC register headers, including nearby SDMA0 versions and GC/OSS shift-mask headers. Those files can share field names but may differ in masks, supported queues, and register ownership.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can silently program the wrong hardware field while still compiling cleanly.
- Shift and mask pairs must remain synchronized. A field's mask must correspond to the bits implied by its shift and width; helper macros assume that relationship.
- Generated macro names are part of the compile-time API. Renaming a register, changing an instance prefix, or changing a field suffix breaks token-pasting and direct macro references in driver code.
- Reserved-field masks must not be casually used for writes. Several type-map and control registers expose `RESERVED` masks, but consumers generally need to preserve or avoid reserved bits according to hardware rules.
- Queue-family repetition is high-risk for copy/paste or generator drift. GFX, PAGE, and RLC0-RLC5 fields look nearly identical, but instance prefixes determine which queue context is being configured.
- The visible RLC queue coverage is incomplete. RLC5 is cut mid-definition at line 2561, so any chunk-local validator will see an unmatched `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT` unless it accounts for the next chunk.
- Some fields represent privilege, VMID, VF/PF, doorbell, and IOV violation state. Incorrect use can affect isolation between GPU clients or virtual functions.
- Address and pointer fields expose alignment requirements through low-bit masks. Failing to align before field insertion can truncate meaningful address bits.
- Power, freeze, halt, preempt, and reset fields can stall or disrupt SDMA execution if written in the wrong order by consumers.
- The include guard is opened in this chunk but the closing `#endif` is outside the requested range. This chunk is not a standalone compilable header slice.

## Unresolved Cross-Chunk References

- Lines after 2561 contain the rest of `SDMA0_RLC5_DUMMY_REG`, later RLC5 fields, likely additional RLC queue instances or trailing register groups, and the closing include guard.
- The matching offset header is outside this chunk, so absolute MMIO register addresses cannot be derived here.
- The driver source files that actually include this generated header and decide write order, polling loops, reset sequencing, and queue initialization are outside this chunk.
- Hardware semantics that distinguish read-only status bits, write-one-to-clear bits, reserved bits, and firmware-owned fields are not fully encoded by shifts and masks alone.
- The generator or authoritative ASIC register database is not present in this chunk, so the origin of version-specific differences from SDMA0 4.0, GC 10.3, OSS, or later SDMA headers remains external.


### chunk_25700c578c56_0002 lines 2562-2992

# Chunk Research: chunk_25700c578c56_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`
Line range: 2562-2992

## Scope

This chunk is the final generated register-field mask segment for SDMA0 4.2. It contains only C preprocessor constants and the closing `#endif` for the file include guard. There are no functions, structs, enums, inline helpers, executable statements, branches, or direct runtime side effects.

The visible range contains 331 `#define` entries: 165 `__SHIFT` constants and 166 `_MASK` constants. It starts mid-register at `SDMA0_RLC5_DUMMY_REG__DUMMY_MASK`, continues through the tail of RLC5, all visible RLC6 queue field definitions, all visible RLC7 queue field definitions, and ends with the header guard terminator.

## APIs And Exported Surface

The exported surface is the generated macro namespace for SDMA0 RLC compute queue register bitfields:

- `SDMA0_RLC<n>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware field.
- `SDMA0_RLC<n>_<REGISTER>__<FIELD>_MASK`: register-width mask for the same field.

Visible RLC5 coverage is the tail of that queue block:

- `DUMMY_REG` full-width dummy field mask, with its shift outside the chunk.
- WPTR poll address high/low fields, where low addresses are 4-byte aligned via shift `0x2` and mask `0xFFFFFFFC`.
- `RB_AQL_CNTL` fields for AQL enable, AQL packet size, and packet step.
- `MINOR_PTR_UPDATE` enable bit.
- `MIDCMD_DATA0` through `MIDCMD_DATA8`, each full-width data fields.
- `MIDCMD_CNTL` fields for data validity, copy mode, split state, and preempt allowance.

RLC6 and RLC7 each expose the same queue programming surface:

- Ring buffer setup: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, and RPTR/WPTR poll address fields.
- Indirect buffer setup: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, and `SKIP_CNTL`.
- Queue state/status: `CONTEXT_STATUS`, `STATUS`, `DOORBELL`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Context save/preemption fields: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, and mid-command `MIDCMD_*` registers.
- AQL/minor pointer controls: `RB_AQL_CNTL` and `MINOR_PTR_UPDATE`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated hardware register layout:

1. Complete the last fields of `SDMA0_RLC5`.
2. Define a full repeated register-field map for `SDMA0_RLC6`.
3. Define a full repeated register-field map for `SDMA0_RLC7`.
4. Close the `_sdma0_4_2_0_SH_MASK_HEADER` include guard.

Runtime behavior is supplied by AMDGPU code that includes this header and combines these masks/shifts with register access helpers such as field packing/extraction and MMIO read/modify/write operations.

## State And Data Model

This chunk models hardware register state only; it does not allocate or mutate software state.

The represented state includes:

- Ring buffer enablement, sizing, byte swapping, privilege, VMID assignment, and read-pointer writeback policy in `RB_CNTL`.
- Ring/IB base addresses and pointer offsets. Several low-address fields deliberately mask off low bits (`0xFFFFFFFC`, `0xFFFFFFE0`, or `0x003FFFFC`) to encode hardware alignment requirements.
- Write-pointer polling controls, including enable bits, swap, F32 polling, polling frequency, idle-poll count, and WPTR poll memory address.
- Doorbell enable/captured state, doorbell log data, and doorbell offset.
- Context status bits for selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable state.
- IB preemption, context save area addresses, outstanding read/write watermarks, AQL packet controls, and mid-command save/restore data.

Most masks are 32-bit values with an `L` suffix. Consumers should continue using the existing unsigned register access idioms so high-bit masks and full-width masks are not misinterpreted through signed arithmetic.

## Dependencies

- The file-level include guard and address-block context begin before this chunk; line 2992 is only the closing guard.
- Register address macros are not defined here. The matching companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_offset.h`, where the corresponding RLC5 addresses around `mmSDMA0_RLC5_*`, RLC6 addresses around `mmSDMA0_RLC6_*`, and RLC7 addresses around `mmSDMA0_RLC7_*` are defined.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes both `sdma0/sdma0_4_2_offset.h` and this mask header. In that source, visible golden settings reference RLC5-RLC7 `RB_RPTR_ADDR_LO` and `RB_WPTR_POLL_CNTL` registers, while the general RLC stop/resume routines are mostly stubbed for compute queues in this driver version.
- Semantic interpretation depends on AMD SDMA hardware documentation and common AMDGPU register helper macros outside this chunk; the generated names do not encode read-only, write-one-to-clear, firmware-owned, or sequencing requirements.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits are high risk because a one-bit shift or mask error can silently misprogram SDMA compute queues.
- Queue-control fields are operationally sensitive: incorrect `RB_ENABLE`, `IB_ENABLE`, VMID, privilege, doorbell, preempt, or address field use can break queue scheduling or DMA command processing.
- Alignment masks are easy to misuse. Address values must be shifted/masked according to the macro pair, not treated as raw byte addresses in every field.
- RLC6 and RLC7 are mechanically repeated. That makes pattern auditing useful, but also means generator drift or accidental prefix substitution can create queue-specific errors that compile cleanly.
- The chunk closes the whole header. Any automated chunk merger must account for the fact that line 2992 is structural include-guard syntax, not another register definition.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning and most of `SDMA0_RLC5`, including `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT` immediately before this range and the earlier RLC5 ring, IB, status, doorbell, watermark, CSA, and preempt definitions.
- Earlier file context: contains the copyright/license header, `_sdma0_4_2_0_SH_MASK_HEADER` include guard open, address-block comment, and SDMA0/RLC0-RLC4 register-field definitions.
- Companion offset header: `sdma0_4_2_offset.h` supplies the `mmSDMA0_RLC5_*`, `mmSDMA0_RLC6_*`, and `mmSDMA0_RLC7_*` register addresses that pair with these masks/shifts.
- Runtime users: AMDGPU call sites outside this generated header decide which fields are read, written, preserved, or masked during hardware initialization, golden-register programming, debugging, and queue control.

