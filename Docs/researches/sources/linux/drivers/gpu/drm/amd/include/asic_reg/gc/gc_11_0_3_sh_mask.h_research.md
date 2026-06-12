# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4d8dc2abeaa0_0001: lines 1-2558
- chunk_36bdb2fd0afa_0002: lines 2559-5104
- chunk_e80d77588eca_0003: lines 5105-7506
- chunk_57a2a7497d8e_0004: lines 7507-9883
- chunk_f3f4b167832b_0005: lines 9884-12216
- chunk_fa1d1f95ae75_0006: lines 12217-14602
- chunk_11bedd40ca08_0007: lines 14603-17264
- chunk_a030af384069_0008: lines 17265-19702
- chunk_7295070e136e_0009: lines 19703-22217
- chunk_001326465e4d_0010: lines 22218-24666
- chunk_0c584d92621c_0011: lines 24667-27060
- chunk_bbf841fec7b0_0012: lines 27061-29650
- chunk_9a9f21e90250_0013: lines 29651-32360
- chunk_fa3ff903cec5_0014: lines 32361-34948
- chunk_67c78902c00d_0015: lines 34949-37514
- chunk_c6dea08228a5_0016: lines 37515-39992
- chunk_0057a004c370_0017: lines 39993-42421
- chunk_f33de5821647_0018: lines 42422-44690

## Synthesized Findings

### chunk_4d8dc2abeaa0_0001 lines 1-2558

# Chunk Research: chunk_4d8dc2abeaa0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 1-2558

## Scope

This chunk is the opening slice of the generated GC 11.0.3 shift/mask header. It contains the AMD MIT-style license, opens the `_gc_11_0_3_SH_MASK_HEADER` include guard, and defines bitfield metadata for the `gc_sdma0_sdma0dec` address block.

The range is data-only C preprocessor content. It has no structs, enums, functions, inline helpers, or executable statements. The visible definitions cover SDMA0 top-level control/status/configuration fields, UTCL1/XNACK/invalidation/status fields, clock-gating and error-report fields, and repeated SDMA0 queue field layouts from queue 0 through the start of queue 7. The chunk ends in the middle of `SDMA0_QUEUE7_RB_AQL_CNTL`: only `AQL_ENABLE__SHIFT` and `AQL_PACKET_SIZE__SHIFT` are visible before line 2558.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are the field companion to register-offset macros in `gc_11_0_3_offset.h`. Consumers pass the register and field names to helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`, which depend on exact token names.
- Lines 1-2558 contain 2,119 `#define` directives: one include-guard macro, 1,060 `__SHIFT` field-position macros, and 1,058 `_MASK` field-mask macros. The shift/mask count is intentionally unbalanced because this chunk cuts through the `SDMA0_QUEUE7_RB_AQL_CNTL` field list before the corresponding masks.
- Top-level SDMA0 register families in this chunk include `SDMA0_DEC_START`, `F32_MISC_CNTL`, global timestamp words, `POWER_CNTL`, `CNTL`, `CHICKEN_BITS`, `GB_ADDR_CONFIG`, ring/IB fetch offsets, status registers, process quantum controls, watchdog, EDC counters, atomic preop controls, UTCL1 controls/statuses, relax-ordering LUT, physical address registers, global quantum, error logs, dummy registers, F32 counter, RLC clock-gating control, GPU IOV violation logs, AQL status, TLBI/GCR control, tiling/hash, interrupt status, hole address registers, clock-gating status, scratch RAM, timestamp, queue reset, CE control, and FED status.
- Queue-local register families are repeated for `SDMA0_QUEUE0` through `SDMA0_QUEUE6`, then partially for `SDMA0_QUEUE7`. Each complete visible queue block defines ring-buffer control/base/read-pointer/write-pointer fields, indirect-buffer control and base/size fields, skip count, context status, doorbell and doorbell-log fields, CSA address, schedule control, IB remaining/preempt fields, dummy register, write-pointer poll address, AQL control, minor pointer update, RB preempt, mid-command data registers, and mid-command control.
- Common field semantics are encoded by names rather than C types. Examples include enable bits (`RB_ENABLE`, `IB_ENABLE`, `AQL_ENABLE`), ring sizing and VMID fields (`RB_SIZE`, `RB_VMID`, `CMD_VMID`), address alignment fields (`ADDR` shifted by 2 or 5 with low-bit masks cleared), writeback/polling fields, status/idle/exception fields, preemption fields, and data payload fields with full `0xFFFFFFFFL` masks.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that alter later code generation through macro expansion.

The usual consuming flow is:

1. A GC 11.0.3 implementation includes `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Driver code computes register addresses using `reg...` offset macros and SOC15/amdgpu register access helpers.
3. Driver code builds or decodes register values with `REG_SET_FIELD`, `REG_GET_FIELD`, direct shifts, and direct masks from this header.
4. The resulting values are written to or read from SDMA, GCVM, RLC, IMU, and related hardware registers.

For the visible SDMA queue fields, the indirect control flow is queue setup and teardown: KFD/amdgpu v11 SDMA code constructs MQD fields such as `sdmax_rlcx_rb_cntl`, waits for `CONTEXT_STATUS.IDLE`, programs doorbells/read/write pointers/base addresses, toggles `MINOR_PTR_UPDATE`, and enables the ring via `RB_CNTL.RB_ENABLE`. This chunk does not execute that sequence, but its masks and shifts define how those register values are packed.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe hardware register state: SDMA engine enablement, interrupt enables, preemption modes, page fault/null/retry reporting, queue context status, doorbell capture/logging, read/write pointer locations, indirect-buffer state, AQL behavior, UTCL1 page/invalidation/XNACK state, clock-gating status, EDC counters, GPU IOV violation details, and RLC/FED error indicators.
- Address and offset fields encode alignment constraints. For example, many low address fields use `__SHIFT 0x2` with `0xFFFFFFFCL`, and IB base low fields use `__SHIFT 0x5` with `0xFFFFFFE0L`; consumers must pass already-compatible addresses or deliberately shift/truncate.
- Queue field definitions are structurally repeated, so consumers often use queue 0 field names plus per-queue register-offset arithmetic. That makes queue 0 field correctness important even when runtime code targets queues 1-7.
- Because masks use `L` suffix constants and include high-bit masks such as `0x80000000L`, type width and signedness assumptions remain part of the inherited Linux C macro contract.

## Dependencies

- Direct same-family companion header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h` supplies the `reg...` offsets that pair with these field masks/shifts.
- Direct GC 11.0.3 include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`.
- `gfx_v11_0_3.c` uses this header style with `REG_GET_FIELD` for RLC FED status fields, including SDMA FED error routing; those particular fields are outside this chunk, but the dependency pattern is the same.
- `gfxhub_v3_0_3.c` uses the same header with GCVM field masks/shifts for VM invalidation, L2 fault status printing, L1/L2 setup, and protection-fault control; most GCVM fields are outside this chunk, but the visible SDMA UTCL1 and queue definitions share the same generated API.
- `imu_v11_0_3.c` includes this header while programming GC 11.0.3 golden register values, including SDMA self-load control fields later in the full file.
- Versioned KFD/amdgpu v11 SDMA code such as `amdkfd/kfd_mqd_manager_v11.c` and `amdgpu/amdgpu_amdkfd_gfx_v11.c` uses matching `SDMA0_QUEUE0_*` field names to pack MQD state and program SDMA RLC queues. Those files may include shared/version wrapper headers rather than this exact file on every build path, but they are concrete consumers of the visible macro contract.
- Macro expansion depends on core AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, `SOC15_REG_OFFSET`, and `RREG32_SOC15` from the surrounding AMDGPU register-access infrastructure.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any single-bit error in a shift or mask can silently set, clear, or decode the wrong hardware field while preserving compilation.
- Shift and mask macros are normally paired per field. The only visible pair imbalance in this chunk is caused by the artificial line boundary at `SDMA0_QUEUE7_RB_AQL_CNTL`; the remaining shifts and masks are expected in the next chunk.
- Duplicate field layouts across queue instances are intentional. Manual edits must preserve queue-to-queue symmetry unless a hardware revision specifically documents an instance-specific difference.
- Address fields with low bits masked off are easy to misuse. Incorrect caller-side shifting can corrupt queue base pointers, read/write pointer writeback addresses, CSA addresses, or IB base addresses.
- High-impact fields in this chunk gate interrupts, preemption, page fault reporting, doorbells, ring enablement, VMID selection, and fault/status interpretation. A wrong definition can cause hangs, lost interrupts, invalid memory accesses, false idle detection, or failed queue preemption.
- Generated reserved fields, dummy registers, and chicken bits should not be normalized away. They preserve hardware ABI names and sometimes carry workaround or debug state used by downstream code.
- The include guard opens here and closes much later in the full 44,690-line file, so this line range is not a standalone complete header.
- Because this is a generated ASIC register header, hand changes are risky. Regeneration from the authoritative register database is safer than local patching unless the hardware correction is explicitly reviewed.

## Unresolved Cross-Chunk References

- The continuation after line 2558 contains the rest of `SDMA0_QUEUE7_RB_AQL_CNTL`, `SDMA0_QUEUE7` minor-pointer/RB-preempt/mid-command fields, later SDMA0 queue instances, SDMA1 and other GC block field definitions, and the final `#endif`.
- Offset definitions for all visible registers are outside this chunk in `gc_11_0_3_offset.h`; this chunk alone cannot identify MMIO addresses.
- Later chunks contain field definitions that the direct GC 11.0.3 users visibly reference, such as RLC FED, GCVM/GCMC, IMU, and SDMA self-load control fields.
- Runtime behavior for SDMA queue loading, MQD packing, VM setup, IMU golden programming, RAS/FED handling, and interrupt dispatch lives outside this generated header.
- The hardware generator source or register database that explains field ordering, reserved ranges, queue repetition, and any GC 11.0.3-specific deviations is not visible in this chunk.


### chunk_36bdb2fd0afa_0002 lines 2559-5104

# Chunk Research: chunk_36bdb2fd0afa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 2559-5104

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header slice. It contains only preprocessor constants: 2,128 `#define`s following the `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` naming contract, plus register grouping comments. There are no functions, types, executable statements, include directives, or local conditionals inside the requested range.

The range starts in the middle of the `SDMA0_QUEUE7_RB_AQL_CNTL` definition: earlier shift definitions and the register marker for that group are in the previous chunk. It then finishes the tail of `SDMA0_QUEUE7` mid-command and preemption metadata before entering the `// addressBlock: gc_sdma0_sdma1dec` block. Most of the chunk covers `SDMA1` global registers and queue register metadata for queues 0 through 6, then it reaches the first part of `SDMA1_QUEUE7` and ends after `SDMA1_QUEUE7_CONTEXT_STATUS`.

## APIs And Data Contract

The API surface is the macro set consumed by AMDGPU register helpers elsewhere. For each hardware field, this header exposes:

- `REGISTER__FIELD__SHIFT`: the low-bit position of `FIELD` in `REGISTER`.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for `FIELD`.

Representative examples include `SDMA1_CNTL__MIDCMD_PREEMPT_ENABLE__SHIFT` and `_MASK`, `SDMA1_STATUS_REG__RB_EMPTY__SHIFT` and `_MASK`, `SDMA1_QUEUE0_RB_CNTL__RB_ENABLE__SHIFT` and `_MASK`, and `SDMA1_QUEUE6_RB_AQL_CNTL__AQL_PACKET_SIZE__SHIFT` and `_MASK`.

Consumers are expected to use token-pasting register helpers rather than direct string lookup. The textual naming contract is therefore as important as the numeric values: a typo in `REGISTER` or `FIELD` breaks macro expansion, while an incorrect shift or mask can corrupt an adjacent hardware bitfield.

## Register Families Covered

The visible `SDMA0` material is only the tail of queue 7:

- `SDMA0_QUEUE7_RB_AQL_CNTL` completion fields, including packet step, mid-command preempt controls, and overlap enable.
- `SDMA0_QUEUE7_MINOR_PTR_UPDATE`, `SDMA0_QUEUE7_RB_PREEMPT`, eleven `MIDCMD_DATA` registers, and `SDMA0_QUEUE7_MIDCMD_CNTL`.

The `SDMA1` global block covers engine-level control and status metadata:

- Start, wakeup, timestamp, power control, and main `SDMA1_CNTL` interrupt/control fields.
- Tuning and compatibility registers such as `CHICKEN_BITS`, `CHICKEN_BITS_2`, burst/combine controls, clock-gating overrides, watermarks, and reserved high-bit fields.
- Address and memory-layout metadata through `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `TILING_CONFIG`, `HASH`, physical address fields, hole address fields, and read-pointer/IB fetch offsets.
- Status and diagnostics through `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `FED_STATUS`, `ERROR_LOG`, `INT_STATUS`, EDC counters/configuration, IOV violation logs, AQL status, checksum registers, and scratch/dummy registers.
- Scheduling, reset, timeout, atomic, UTCL1, TLBI/GCR, credit, queue-status, watchdog, process quantum, global quantum, and CE-control fields.

The queue sections repeat a common per-queue register shape for `SDMA1_QUEUE0` through `SDMA1_QUEUE6`, with the same pattern beginning for `SDMA1_QUEUE7`:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect-buffer metadata: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue state and scheduling: `SKIP_CNTL`, `CONTEXT_STATUS`, `SCHEDULE_CNTL`, `PREEMPT`, `RB_PREEMPT`, `MINOR_PTR_UPDATE`, and queue reset/status references through global registers.
- Doorbell and polling state: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Context save area and mid-command state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

## Control Flow

There is no local control flow. Runtime behavior is created only when driver code includes this header and uses these constants in register read, write, or read-modify-write helpers.

Typical external control flow is:

1. SDMA setup code selects the SDMA1 engine or one of its queues.
2. A register helper expands a register/field token into this header's `__SHIFT` and `_MASK` constants.
3. The helper packs or extracts a bitfield, then accesses the paired register address from another generated header.
4. Hardware behavior occurs in the SDMA engine: ring-buffer enablement, write-pointer polling, doorbell handling, IB execution, preemption, context switching, queue reset, AQL handling, fault/status reporting, or interrupt generation.

This chunk does not encode sequencing, polling loops, memory barriers, timeout policy, or read-only versus write-one-to-clear semantics. Those rules must come from consumer code or the hardware specification.

## State And Semantics

The state represented here is hardware register layout, not C storage. Most masks are 32-bit values with an `L` suffix; fields range from single-bit flags to full-register `0xFFFFFFFFL` data fields.

Important state categories visible in this chunk include:

- Engine control flags: trap enable, semaphore wait interrupts, data/fence byte swapping, mid-command preemption, TMZ mid-command preemption, page fault/null/retry interrupts, performance counter enable, world-switch, DRM restore, context-empty, frozen, IB-preempt, and RB-preempt interrupts.
- Engine liveness and fault state: idle/full/empty flags, command/MC/CE/SEM/INT stalls, active queue id, outstanding memory/TLBI/GCR work, XNACK fault/null/timeout status, queue enable status, write-pointer poll page exceptions, and FED ECC indicators.
- Queue execution state: ring-buffer enable/size/VMID/privacy, RPTR/WPTR offsets, IB enable/swap/VMID/privacy, context selected/idle/expired/exception/preempt-disable state, and write-pointer update failures.
- Notification and scheduling state: doorbell enable/capture/log/offset, process and local IDs, context quantum, global quantum, per-process quantum, watchdog timeout counts, queue status nibbles, and queue reset request bits.
- Address-bearing fields: ring buffer base, read-pointer writeback address, write-pointer poll address, context-save-area address, IB base, physical address, hole address, and GPU IOV violation address.
- AQL and mid-command state: AQL enable, packet size, packet step, mid-command preempt enable/data restore, overlap enable, minor pointer update, mid-command data words, data-valid, copy-mode, split-state, and allow-preempt controls.

Several repeated address fields have low-bit alignment encoded in the shift/mask pair, such as `ADDR__SHIFT` of `0x2` with `0xFFFFFFFCL` masks, or IB base low addresses shifted by `0x5` with `0xFFFFFFE0L`. Consumer code must preserve these alignment assumptions.

## Dependencies

This chunk depends on the surrounding generated header for the file guard, license, and preceding/following register definitions. It also depends on paired GC 11.0.3 address headers that define the register offsets or indices; this shift/mask file alone does not say where any `SDMA1_*` register is located.

Likely consumers are AMDGPU SDMA, queue, interrupt, reset, virtualization, and debug paths that use AMD register helpers such as `REG_SET`, `REG_GET`, `REG_SET_FIELD`, `REG_GET_FIELD`, or related token-pasting macros. The helper layer supplies the compile-time expansion from `SDMA1_QUEUE0_RB_CNTL` plus `RB_ENABLE` to this header's mask/shift constants.

The queue blocks are mechanically repeated, so code may compute queue register addresses from offsets while still using these per-queue field names. Any shared queue-management logic must keep the per-queue macro names, address aliases, and queue numbering aligned.

## Risks And Edge Cases

- The chunk begins mid-register. `SDMA0_QUEUE7_RB_AQL_CNTL__AQL_ENABLE__SHIFT` and `AQL_PACKET_SIZE__SHIFT`, plus the `//SDMA0_QUEUE7_RB_AQL_CNTL` marker, are outside this range.
- The chunk ends after `SDMA1_QUEUE7_CONTEXT_STATUS`; the remaining `SDMA1_QUEUE7` doorbell, schedule, AQL, preempt, and mid-command register fields continue in the next chunk.
- Manual edits to generated masks can silently damage hardware programming. There are no local assertions proving that a mask width matches its shift or that reserved masks are preserved.
- Several fields are privileged or security-sensitive by name, including VMID/privacy fields, TMZ status/control, GPU IOV violation logs, VF/VFID fields, physical address fields, page-fault controls, and context-save addresses. Misprogramming can affect isolation or fault reporting.
- Ring-buffer, IB, RPTR/WPTR, doorbell, and poll-address fields represent producer/consumer state shared with hardware and sometimes firmware. Incorrect alignment, stale write pointers, or wrong swap settings can hang queue execution.
- Preemption and mid-command state fields are split across global controls, per-queue controls, AQL controls, and mid-command data registers. Enabling preemption without matching restore/data state may leave hardware unable to resume a queue correctly.
- Reserved fields are explicitly masked in several registers. Consumer code should avoid setting reserved bits unless an external hardware sequence requires it.
- Status fields may be sticky, self-clearing, read-only, or write-one-to-clear, but this header does not encode access type. Consumers need register documentation or established driver sequences before writing diagnostic/status registers.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the full `SDMA0_QUEUE7_RB_AQL_CNTL` definition and for the earlier `SDMA0_QUEUE7` queue fields before line 2559.
- The next chunk is needed to complete `SDMA1_QUEUE7`; this range stops before its doorbell, CSA, schedule, AQL, preempt, minor-pointer, and mid-command data/control fields.
- The address-definition companion for `gc_11_0_3` is required to map these masks to MMIO or indirect register offsets.
- Runtime consumers are outside this chunk, so actual SDMA1 initialization, queue bring-up/tear-down, reset, page-fault handling, interrupt handling, and preemption sequencing cannot be proven here.
- The generator or authoritative ASIC register specification is not visible in this slice; field semantics beyond names, bit positions, and masks remain externally defined.


### chunk_e80d77588eca_0003 lines 5105-7506

# Chunk Research: chunk_e80d77588eca_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 5105-7506

## Scope

This chunk is a middle slice of the generated GC 11.0.3 shift/mask header. It defines C preprocessor constants for register bitfields, using the conventional `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro API consumed by AMDGPU register helpers.

The range is data-only header content. It contains no functions, structs, enums, executable statements, or include-guard boundaries. The visible span starts at `SDMA1_QUEUE7_DOORBELL`, after the preceding chunk has already defined the beginning of `SDMA1_QUEUE7_CONTEXT_STATUS`, and it ends inside the `IA_UTCL1_STATUS_2` field list before that register's final shift and mask macros.

Visible address blocks are:

- Tail of SDMA1 queue 7 context/register state before a new address-block marker.
- `gc_sdma0_sdma0hypdec` and `gc_sdma0_sdma1hypdec`: SDMA0/SDMA1 hypervisor decode fields.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`: SDMA performance counter setup fields.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`: SDMA performance counter data/result fields.
- `gc_grbmdec`: GRBM status, reset, trap, read/write error, fence, scratch, and virtualization fields.
- `gc_cpdec`: command processor status, busy/stall, queue, threshold, interrupt debug, and private-violation fields.
- Start of `gc_padec`: VGT FIFO/latency fields and the beginning of `IA_UTCL1_STATUS_2`.

The chunk contains 2,178 visible `#define` lines across 197 register names: 1,094 `__SHIFT` macros and 1,084 `_MASK` macros. The mismatch is expected for this line range because the chunk ends before the `IA_UTCL1_STATUS_2` mask definitions.

## APIs And Data Defined

The public API surface is the macro namespace for field extraction and construction. Consumers use these constants with AMDGPU helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, register-table update helpers, or direct mask/shift expressions after reading or before writing GC registers from the matching offset header.

Major macro families in this chunk include:

- SDMA1 queue 7 fields: doorbell enable/capture/log/offset fields, CSA address halves, scheduling IDs and context quantum, indirect-buffer remaining/preempt fields, write-pointer polling address fields, AQL controls, minor pointer update, ring-buffer preempt request, and mid-command data/control fields.
- SDMA0 and SDMA1 hypervisor decode fields: ucode address/data and broadcast ucode registers, VM context base/control, active VF/PF function identification, virtual reset request bits, context/public register-type bitmaps, VM control, and F32 control fields.
- SDMA performance setup and data fields: per-counter config fields for event select, instance select, unit mask, start/count/clear controls, result counter selection, misc controls, counter select registers, and 32-bit low/high result halves.
- GRBM fields: global control/skew, status and per-shader-engine status bits, soft-reset bits for major GC clients, graphics clock enables, read/write error decode fields, interrupt control, trap address/data/masks, DSM bypass, chip revision, RSMU config/read-error fields, IH credit, power-control fields, UTCL2 invalidation ranges, invalid pipe, fence ranges, scratch registers, and async VF violation programming.
- CP fields: CPC/CPF debug controls; CPC/CPF/CP status, busy, stalled, and free-count registers; MEC/ME/PFP header and instruction-pointer dumps; scratch index/data; halted/stalled state counters; ring-buffer read pointers; write-pointer poll controls; ROQ/STQ/MEQ threshold, availability, and pointer status fields; command index/data fields; CP interrupt debug status; and private violation address fields.
- PA/VGT start fields: VGT DMA/draw FIFO depth fields, VGT memory-controller timestamp resolution, and the first IA UTCL1 status fields.

This header does not define register offsets. The paired offset API for these same registers lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, for example `regSDMA1_QUEUE7_DOORBELL`, `regGRBM_STATUS2`, `regCP_INT_STAT_DEBUG`, and `regIA_UTCL1_STATUS_2`.

## Control Flow

There is no runtime control flow in this chunk. All content is preprocessor data used at compile time.

The consuming control pattern is indirect:

1. A GC 11.0.3 implementation file includes `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Code reads or writes a register via a generated offset such as `regGRBM_STATUS2`.
3. Helper macros combine the raw register value with a field's shift and mask macro, for example to test whether a block is busy, decode a violation source, set a soft-reset bit, program a counter selector, or update a queue-control field.
4. Driver logic branches on the extracted value or writes the constructed value back to MMIO.

The header therefore affects control flow only through its consumers. A wrong shift or mask can make later driver code take the wrong idle/reset/error path even though this file has no branches.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state layout.

State interpreted or programmed by consumers includes:

- SDMA queue doorbells, polling addresses, AQL mode, preemption, scheduling, CSA address, and mid-command save/restore state.
- SDMA microcode, virtualization, VM context, public/context register save masks, F32, and performance-counter state for both SDMA engines.
- GRBM global graphics busy/idle state, per-SE busy state, soft reset selection, clock enable state, trap and fault capture, read/write error metadata, RSMU/IH/fence/scratch state, and VF violation programming.
- CP pipeline state across CPC, CPF, MEC, ME, and PFP, including busy/stall diagnostics, command queues, ring buffers, ROQ/STQ/MEQ watermarks and pointers, interrupt debug bits, and private violation capture.
- PA/VGT/IA status at the end of the chunk, including FIFO depths, timestamp resolution, and partial IA UTCL1 busy/fault/retry/PRT status layout.

Because these are generated hardware bitfield definitions, the core data invariant is exact agreement with the ASIC register specification. The field names, numeric shifts, masks, and suffix conventions are all part of the compile-time API.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c` includes both `gc_11_0_3_offset.h` and this `gc_11_0_3_sh_mask.h` for GC 11.0.3 register access.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c` also includes this header and uses the matching offset header while programming IMU/RLC golden values.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, provides the `reg*` register addresses that pair with this chunk's field macros.
- Generic AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and `SOC15_REG_OFFSET` rely on the exact macro names produced here.
- Neighbor GC generated headers for other ASIC revisions are similar but not authoritative for GC 11.0.3. Cross-version field names can match while individual shifts, masks, or available fields differ.

## Risks And Invariants

- Shift/mask pairs must remain synchronized. A mask that does not correspond to its shift can silently corrupt field extraction or writes.
- Token-pasting helpers depend on exact names. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks consumers even if the numeric value is unchanged.
- This chunk is not standalone. Local validation must account for the chunk starting after `SDMA1_QUEUE7_CONTEXT_STATUS` and ending before `IA_UTCL1_STATUS_2` is complete.
- Full-width masks such as `0xFFFFFFFFL` and aligned address masks such as `0xFFFFFFFCL` are intentional. Simplifying or normalizing them can remove address-alignment semantics used by readers.
- Bitmap registers such as `SDMA*_CONTEXT_REG_TYPE*`, `SDMA*_PUB_REG_TYPE*`, `GRBM_SOFT_RESET`, and many CP busy/stall registers encode many independent boolean fields in one register; a one-bit shift error changes the meaning of a different hardware block.
- Reserved fields are still part of the hardware layout. Removing reserved macros or reusing their bit ranges for adjacent fields can change generated API compatibility and diagnostic behavior.
- Repeated SDMA0/SDMA1 blocks are deliberately parallel. Copy/paste repair must preserve the engine prefix; mixing SDMA0 and SDMA1 names would compile in some contexts but address or decode the wrong engine state.
- Diagnostic/status fields are often read during reset, fault, RAS, hang, or idle paths. Incorrect masks may hide a real busy or error condition and lead to unsafe reset sequencing or misleading logs.

## Unresolved Cross-Chunk References

- Lines before 5105 contain the earlier `SDMA1_QUEUE7_CONTEXT_STATUS` definitions and the start of the larger SDMA queue-register sequence. This chunk begins immediately after that register's mask list.
- Lines after 7506 complete `IA_UTCL1_STATUS_2` with `PRT_UTCL1ID` and all visible mask definitions, then continue through the rest of `gc_padec` and later GC blocks.
- The include guard, license, initial SDMA0/SDMA1 decode blocks, and final `#endif` are outside this requested range.
- Register offsets and base-index data are outside this chunk in `gc_11_0_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Executable consumers that interpret these fields are outside this generated header, primarily AMDGPU GC, SDMA, IMU/RLC, reset, interrupt, and diagnostic paths.
- The hardware register database or generator that produced the header is not present in this chunk, so reasons for gaps, reserved bit ranges, and block ordering remain external.


### chunk_57a2a7497d8e_0004 lines 7507-9883

# Chunk Research: chunk_57a2a7497d8e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 7507-9883

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.3 shader/mask header. It contains C preprocessor `#define` constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `IA_UTCL1_STATUS_2` field list, then covers the remainder of the `gc_padec` address block, complete `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, and `gc_gdsdec` blocks, and the beginning of `gc_rbdec`. It ends partway through the `DB_DEBUG5` shift definitions before the rest of that register's shifts and all of its masks.

## APIs And Data Defined

The public surface in this chunk is a set of macro pairs named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with matching register-offset macros from the GC 11.0.3 offset header and AMDGPU register helpers to update individual MMIO bitfields.

The visible register families are:

- PA/GE/WD/VGT front-end and primitive assembly controls: `WD_CNTL_STATUS`, `CC_GC_PRIM_CONFIG`, `WD_QOS`, `WD_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `CC_GC_SA_UNIT_DISABLE`, `GE_RATE_CNTL_1`, `GE_RATE_CNTL_2`, `VGT_SYS_CONFIG`, `GE_PRIV_CONTROL`, `GE_STATUS`, `VGT_GS_MAX_WAVE_ID`, `GFX_PIPE_CONTROL`, `CC_GC_SHADER_ARRAY_CONFIG`, `GE2_SE_CNTL_STATUS`, `VGT_RESET_DEBUG`, `GE_SPI_IF_SAFE_REG`, `GE_PA_IF_SAFE_REG`, `PA_CL_CNTL_STATUS`, `PA_CL_ENHANCE`, `PA_CL_RESET_DEBUG`, `PA_SU_CNTL_STATUS`, and `PA_SC_FIFO_DEPTH_CNTL`.
- `gc_sqdec` shader-queue and shader-core controls: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQG_STATUS`, `SQ_FIFO_SIZES`, `SQ_DSM_CNTL`, `SQ_DSM_CNTL2`, `SP_CONFIG`, `SQ_ARB_CONFIG`, host-trap and GL1H status, indirect register access through `SQ_IND_INDEX`/`SQ_IND_DATA`, `SQ_CMD`, watchpoint address/control registers `SQ_WATCH0` through `SQ_WATCH3`, interrupt message/masking controls, and `SQC_MISC_CONFIG`.
- `gc_shsdec` shader-export/SPI/SX controls: large `SX_DEBUG_BUSY*` status masks, `SX_DEBUG_1`, SPI maximum wave ID and graphics controls, DSM controls, EDC counters, SPI busy status, CU enable masks, wavefront lifetime limit/status/debug registers, load-balancer controls, GDS credit sizing, SX export and scoreboard buffer sizes, CSQ wavefront active counters, trap screen registers for P0/P1, and small debug read aliases such as `SPIS_DEBUG_READ` and `BCI_DEBUG_READ`.
- `gc_tpdec` texture/TA/TD controls: `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_CNTL2`, DSM and scratch registers, `TA_CNTL`, `TA_CNTL_AUX`, `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH`.
- `gc_gdsdec` global data share controls: `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, protection fault and VM protection fault fields, EDC counters, OA DED/physical/pipe counters, and DSM controls.
- `gc_rbdec` depth-buffer/render-backend controls through the start of `DB_DEBUG5`: `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, `DB_DEBUG4`, stutter controls, DB credit/watermark/fifo/cacheline controls, last-of-burst controls, ring and memory-arbiter watermarks, `DB_DEBUG6`, `DB_EXCEPTION_CONTROL`, `DB_DEBUG7`, and partial `DB_DEBUG5`.

The chunk contains 2,188 visible `#define` lines. The generated convention is consistent: shift macros hold bit positions, while mask macros hold already-shifted bit masks with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. Its control effect is indirect:

1. A GC 11.0.3 AMDGPU implementation file includes this header.
2. Driver code names a register field through token-pasted macros or direct mask/shift constants.
3. Register helpers use the shift and mask to encode or decode a field inside an MMIO register value.
4. The resulting read/modify/write or decode operation changes hardware state or interprets hardware status.

Because all behavior is mediated by later consumers, this chunk cannot show which fields are programmed during init, reset, power management, interrupt handling, debug collection, or fault handling.

## State And Data Effects

The chunk itself has no mutable state. The constants describe stateful hardware fields, including:

- Front-end busy, UTCL1 fault/retry/PRT status, WD/IA cache control, primitive and shader-array disable masks, GE rate control, reset debug, and PA enhancement controls.
- SQ/SQC/LDS/SPI/SX state around wave scheduling, instruction/data cache behavior, dispatch arbitration, DSM controls, watchpoints, traps, wavefront lifetime accounting, debug busy status, and EDC counters.
- TD/TA texture pipe control, scratch, status, clock/power, and auxiliary behavior fields.
- GDS protection fault reporting, VMID/client status, EDC status, OA counters, and DSM settings.
- DB depth-buffer and render-backend behavior around compression, cache and FIFO sizing, stutter control, LOB generation, memory arbitration, exception/panic handling, residency checks, HTILE/Z/stencil behavior, and debug override flags.

Many fields are status or debug fields; others are control fields whose misuse can alter scheduling, cache behavior, memory request handling, fault reporting, or depth/stencil rendering semantics.

## Dependencies

- Direct local include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`.
- The matching offset definitions are expected in the same generated GC 11.0.3 register family, especially `gc_11_0_3_offset.h`, because this chunk supplies fields but not register addresses.
- Consumers depend on AMDGPU MMIO/register helper macros that combine a register offset with these shift/mask definitions for read, write, and read/modify/write operations.
- The numeric values are tied to the external ASIC register specification or generator that produced the header. The generator is not visible in this chunk.
- Similar generated GC headers for adjacent IP versions may have overlapping names, but the values here are specifically the GC 11.0.3 contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in either a `__SHIFT` or `_MASK` macro can silently program the wrong bitfield or misdecode hardware status.
- Shift and mask pairs must agree. For example, a field shifted by `0x18` should have a mask covering bits 24 and above as appropriate for its width. This chunk is generated, so manual edits are high risk.
- Macro names are part of the API. Token-pasting consumers require exact register and field spelling, including suffixes such as `__SHIFT` and `_MASK`.
- Some ranges are intentionally dense debug surfaces. Static analyzers should not assume a field named `DISABLE_*`, `FORCE_*`, or `SPARE_BITS` is unused or safe to change.
- The chunk has incomplete boundary registers. It starts after earlier `IA_UTCL1_STATUS_2` shifts and ends before the rest of `DB_DEBUG5`, so chunk-local pair checks will report false incompleteness unless neighboring chunks are considered.
- Repeated status/control patterns across `SQ_WATCH*`, `SPI_WF_LIFETIME_*`, `SX_DEBUG_BUSY_*`, and DB debug registers are intentional generated regularity. Mechanical deduplication would break the macro API.
- Values are hardware contracts, not ordinary software constants. Refactoring for style, type changes, or suffix removal can change build behavior or driver semantics.

## Unresolved Cross-Chunk References

- Lines before 7507 contain the opening of `IA_UTCL1_STATUS_2`, including earlier shift definitions for fields whose masks are visible at this chunk start.
- Lines after 9883 contain the remaining `DB_DEBUG5` shift definitions, all `DB_DEBUG5` masks, later `gc_rbdec` registers, and later address blocks plus the header closing guard.
- The matching register offset header is outside this chunk; absolute MMIO addresses cannot be resolved here.
- The runtime call sites that choose when to program these fields are outside this header, primarily in GC/GFX, IMU, and GFXHUB implementation files.
- Field semantics beyond names, shifts, and masks require the ASIC register database or generated source material, which is not present in this chunk.


### chunk_f3f4b167832b_0005 lines 9884-12216

# Chunk Research: chunk_f3f4b167832b_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 9884-12216

## Scope

This chunk covers a generated AMD GC 11.0.3 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for register bit-field shifts and masks, grouped by hardware register comments and several `addressBlock` comments. There are no functions, types, runtime statements, loops, branches, or direct register accesses in this range.

The line range starts in the middle of the `DB_DEBUG5` register block: earlier `DB_DEBUG5__*__SHIFT` definitions are above line 9884, while this chunk contains the remaining `DB_DEBUG5` shifts and all visible `DB_DEBUG5` masks. It then covers depth-buffer, render-backend, graphics backend, color-buffer, GCEA, SPI, and RMI register-field macros. The chunk ends after `RMI_TCIW_FORMATTER1_CNTL__ALL_FAULT_RET1_DATA_MASK`, immediately before the next chunk's `RMI_SCOREBOARD_CNTL` block.

The chunk contains 2,192 `#define` lines: 1,089 shift macros and 1,103 mask macros across 127 visible register names. The shift/mask count is uneven because the chunk begins after some `DB_DEBUG5` shift definitions from the previous range.

## APIs and Entry Points

This header segment exports source-level macro constants consumed by AMDGPU register programming code. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for the same field.

There are no C-callable entry points. The exported API surface is the set of exact preprocessor tokens that driver code, generated register tables, and bitfield helper macros can reference.

The visible macro families are:

- `DB_*` macros for depth-buffer debug, fine-grain clock-gating overrides, FIFO depths, and tile/cache behavior.
- `CC_RB_*` and `GB_*` macros for render-backend redundancy, backend-disable masks, graphics backend address topology, GPU ID, backend mapping, and RB daisy-chain ordering.
- `CB_*` macros for color-buffer hardware controls, DCC configuration, memory arbitration, SRAM clock-gating override, cache evict points, and low-level chicken/debug fields.
- `GCEA_*` macros for the graphics client/event arbiter style register block: DRAM and IO client-to-group maps, group-to-VC maps, lazy settings, CAM controls, burst settings, priority age/queuing/fixed/urgency/quantum controls, SDP arbitration, credit and reserve tables, request control, latency sampling, memory access monitor controls, EDC counters, DSM controls, GL2C/XBR credits, probe control/map, error status, backdoor credit counters, RRET reserve, and enable state.
- `SPI_*` macros for small SPI PQ/event and export throttle controls.
- `RMI_*` macros for request/memory-interface control and status: general controls, status/error reporting, subblock FIFO/inflight status, crossbar config, probe pop logic, UTC XNACK/misc control, demux arbitration, UTCL1 control, UTC unit config, and TCIW formatter controls.

## Register Block Inventory

Visible register groups and boundaries:

- Lines 9884-9919: tail of `DB_DEBUG5`, continuing a register block from the previous chunk.
- Lines 9920-10010: `DB_FGCG_SRAMS_CLK_CTRL`, `DB_FGCG_INTERFACES_CLK_CTRL`, and `DB_FIFO_DEPTH4`.
- Lines 10011-10077: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, `CC_RB_DAISY_CHAIN`, and `GB_ADDR_CONFIG_READ`.
- Lines 10078-10274: `CB_HW_CONTROL_4`, `CB_HW_CONTROL_3`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_DCC_CONFIG`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_FGCG_SRAM_OVERRIDE`, `CB_DCC_CONFIG2`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS`.
- Lines 10274-11264: `addressBlock: gc_gceadec`, covering DRAM/IO maps, DRAM/IO priority controls, and SDP arbitration, priority, credit, tag, VCC, and first VCD reserve registers.
- Lines 11265-11825: `addressBlock: gc_gceadec2`, continuing GCEA SDP reserve/request registers and covering GCEA miscellaneous, latency sampling, MAM, EDC, DSM, GL2C/XBR, probe, error, and miscellaneous status/control registers.
- Lines 11826-11930: `addressBlock: gc_gceadec3`, covering GCEA SDP backdoor command/data/misc credit registers, RRET memory reserve, EDC counter 3, and SDP enable.
- Lines 11931-11959: `addressBlock: gc_spipdec2`, covering `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`.
- Lines 11960-12216: `addressBlock: gc_rmi_rmidec`, covering RMI general control/status, RMI subblock status, RMI XBAR/probe/UTC/demux/UTCL1 controls, UTC unit config, and TCIW formatter controls.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. A register comment identifies a hardware register.
2. Shift macros for that register's fields are emitted.
3. Mask macros for the same fields normally follow.
4. Related registers are grouped under an `addressBlock` comment when the generator emits a new hardware decode block.

The implied downstream flow is that C code includes this header, combines values with the shift and mask constants, and passes the resulting bit patterns to AMDGPU register read/modify/write helpers. This chunk itself does not perform validation, bounds checks, ordering constraints, or side effects.

## State and Data Model

The represented state is GPU hardware register state, not software-owned memory. Major state categories visible in this chunk are:

- Depth-buffer behavior and diagnostics: `DB_DEBUG5` exposes switches for tile cache preload/prefetch, secondary mip tail compression, clear-value update behavior, VRS conflict handling, NoZ power saving, HTILE harvesting, Z/S residency checks, PRT/XNACK behavior, clock separation, and spare bits. `DB_FIFO_DEPTH4` describes OSB table, scoreboard, and event FIFO depths.
- Fine-grain clock gating: `DB_FGCG_SRAMS_CLK_CTRL` has one-bit overrides for 32 SRAM clock domains, while `DB_FGCG_INTERFACES_CLK_CTRL` overrides specific DB interface clocks such as SC quad/tile/wave/free-wave paths, CB export/RMI return, and RMI read/write requests.
- Render backend and graphics backend topology: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, and `GB_GPU_ID` encode enabled/disabled RBs, failed RB indicators, pipe/interleave/packer/shader-engine/RB-per-SE geometry, backend maps, and a small GPU ID field.
- Color buffer configuration: `CB_HW_CONTROL*`, `CB_DCC_CONFIG*`, `CB_HW_MEM_ARBITER_RD/WR`, `CB_FGCG_SRAM_OVERRIDE`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS` describe CB compression, control/debug/chicken switches, memory request arbitration, SRAM overrides, and cache eviction policy points.
- GCEA DRAM/IO arbitration: `GCEA_DRAM_*` and `GCEA_IO_*` registers map clients to groups, groups to VCs, combine/flush or lazy behavior, group/page bursts, priority aging, queuing, fixed priority, urgency, urgency masking, and per-priority quantums for read and write traffic.
- GCEA SDP and reserve state: `GCEA_SDP_*` registers control DRAM/final arbitration, DRAM/IO priority, credits, tag/VCC/VCD reserve values, request controls, backdoor command/data/misc credits, and SDP enablement.
- GCEA monitoring, error, and reliability state: `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, `GCEA_EDC_CNT*`, `GCEA_DSM_CNTL*`, `GCEA_PROBE_*`, `GCEA_ERR_STATUS`, and `GCEA_MISC*` expose latency sampling, monitor selection/masks, EDC counters, DSM mask/hash/control fields, probe routing, status/error flags, client resets, bypass controls, and mode switches.
- SPI flow controls: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL` expose a PQ/event control bit and export FIFO high/low watermark fields.
- RMI control/status: `RMI_GENERAL_CNTL*` covers mask mode, urgent handling, demux merge and arbitration behavior, reorder/write-combine controls, flush timer/disables, and RMI input handling. `RMI_GENERAL_STATUS` and `RMI_SUBBLOCK_STATUS*` expose queue/FIFO free space, inflight counts, UTC external-latency FIFO occupancy, PRT FIFO usage, and overflow/underflow/full/empty indicators.
- RMI routing and UTC/UTCL1 state: `RMI_XBAR_CONFIG`, `RMI_PROBE_POP_LOGIC_CNTL`, `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, and `RMI_UTC_UNIT_CONFIG` define crossbar mux/enables, probe FIFO depths and combine controls, XNACK timer/mode bits, demux arbitration override/timers, VM/page-response/invalidation controls, LFIFO/cache reduction controls, performance-event selectors, snoop/invalidation/permission overrides, fine-grain clock-gating disable, and TMZ request enable masks.
- RMI TCIW formatting: `RMI_TCIW_FORMATTER0_CNTL` and `RMI_TCIW_FORMATTER1_CNTL` define max inflight request fields, reorder disables, write-combine timeout/override behavior, fault return-data controls, and last-of-burst write-combine behavior.

Masks use integer constants with an `L` suffix. Consumers are responsible for aligning field values with the corresponding shift, preserving unrelated register bits, respecting hardware reset values, and sequencing writes where hardware requires it.

## Dependencies

This chunk depends on generated AMD ASIC register metadata for GC 11.0.3. The constants are meaningful only when used with companion register offset/address headers and the AMDGPU driver code that knows when and how to program these registers.

Important dependency surfaces:

- Exact token spelling is part of the source-level ABI for in-tree AMDGPU code. A typo or renamed macro can break compilation or redirect callers to a wrong instance-specific field if a similarly named macro exists.
- The shift and mask values must stay synchronized with hardware register definitions and with sibling generated headers for the same ASIC family.
- The `addressBlock` labels (`gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, `gc_rmi_rmidec`) connect these macros to register address spaces defined elsewhere; this chunk does not include addresses.
- Register access helpers elsewhere are expected to perform read/modify/write, polling, clearing, or write-one-to-clear semantics as appropriate. This header only exposes bit positions and cannot encode side effects.
- Several register families are structurally paired or repeated, especially DRAM vs IO and read vs write GCEA controls, so generated consistency across related macro names is a dependency for maintainability and correct hardware programming.

No includes, conditional compilation, functions, global variables, structs, enums, or external library calls are introduced by this range.

## Risks and Edge Cases

- The chunk begins mid-register. `DB_DEBUG5__DISABLE_FORCE_ZMASK_EXPANDED__SHIFT` through `DB_DEBUG5__SPARE_BITS__SHIFT` are visible here, but earlier `DB_DEBUG5` shifts are in the previous chunk. A merged report must stitch this register together.
- The shift/mask imbalance is expected at this boundary, but automated audits that require equal counts per chunk would flag this slice unless they account for line-range splits.
- Incorrect masks or shifts silently misprogram hardware. There is no C type checking or runtime guard at the macro definition site.
- Several registers mix control, status, error, reset, and override semantics in nearby fields. For example, GCEA error/status fields and RMI status fields should not be treated like ordinary writable configuration bits without consulting the register access semantics in hardware docs or driver call sites.
- Clock-gating, cache, DCC, NoZ, HTILE, PRT/XNACK, UTCL1, and RMI reorder/write-combine controls are performance- and correctness-sensitive. Changing a bit value can affect memory ordering, fault handling, cache coherency, compression behavior, or power state transitions.
- Topology fields such as disabled backends, daisy-chain entries, address config, and backend maps must agree with fused hardware configuration. Using generic values across SKU variants risks enabling unavailable blocks or routing work incorrectly.
- Address/control split patterns are not explicit here. Consumers using GCEA or RMI fields must know whether a register is a normal RW config register, a sampled status register, a counter, a clear-on-read/write register, or an override/debug register.
- The generated naming style has many near-duplicates (`GCEA_DRAM_RD_*` vs `GCEA_DRAM_WR_*`, `GCEA_IO_RD_*` vs `GCEA_IO_WR_*`, `RMI_TCIW_FORMATTER0_*` vs `RMI_TCIW_FORMATTER1_*`). Copy/paste mistakes in consumers can compile while changing the wrong path.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `DB_DEBUG5`, including `DB_DEBUG5__DISABLE_TILE_CACHE_PRELOAD__SHIFT` through `DB_DEBUG5__DISABLE_PSL_AUTO_MODE_FIX__SHIFT`, plus the surrounding `gc_rbdec` block that began before this line range.
- Earlier file chunks contain the file header, include guard start, generator/license context, and many prior GC register blocks. This chunk alone cannot verify whole-header guard closure or global ordering.
- Next chunk context begins with `RMI_SCOREBOARD_CNTL` after line 12216 and continues RMI scoreboard status/control fields. RMI VMID invalidation, flush, and scoreboard behavior cannot be fully described from this chunk alone.
- Companion `*_offset.h` or register-address headers are not present in this slice, so the report cannot map these field macros to numeric register addresses.
- Driver call sites that use these macros are outside this chunk. Any semantic claims about write ordering, reset values, or write-one-to-clear behavior remain inferred from field names and must be confirmed against consumers or hardware documentation.

## Summary

This chunk is a generated register-field map for AMD GC 11.0.3 hardware. It exports shift and mask macros for DB, RB/GB, CB, GCEA, SPI, and early RMI register families. The primary integration contract is exact macro naming and bit accuracy for downstream AMDGPU register programming. The main risks are boundary-split register definitions, silent hardware misconfiguration from bad bitfields, and dense near-duplicate control/status fields whose side effects are not encoded by the macros themselves.


### chunk_fa1d1f95ae75_0006 lines 12217-14602

# Chunk Research: chunk_fa1d1f95ae75_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 12217-14602

## Scope

This chunk is a generated AMD GC 11.0.3 shift/mask header segment. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, runtime branches, or storage definitions.

The range starts cleanly at the `RMI_SCOREBOARD_CNTL` heading and runs through RMI scoreboard/crossbar/spare fields, PMM/GCR fields, UTCL1 fields, GCVM shared and L2 page-fault/virtual-context fields, ATC L2 fields, TLB/translation-assist fields, and the beginning of GCVM invalidate-engine address-range fields. The range ends at the heading `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`; the shift/mask macros for that register begin after this chunk.

The visible API surface is 2,170 `#define` directives: 1,085 `__SHIFT` macros and 1,085 `_MASK` macros, grouped under 200 visible comment headings. The largest namespace in this slice is `GCVM` with 1,542 macros, followed by `RMI`, `GCMC`, `UTCL1`, `GC_ATC`, `GCUTC`, `PMM`, `GCUTCL2`, `GCVML2`, `GCR`, `CC`, and `GCL2TLB`.

## APIs And Data Defined

- Each field is exported through generated macro pairs named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros describe bit positions and masks for GC 11.0.3 registers. They are field definitions, not register addresses; offsets and base indices are supplied by the matching generated offset header.
- RMI definitions cover render-backend flush scoreboarding, VMID invalidation progress/done state, RB running and snapshot counters, crossbar arbiter mode/weights/stall timers, RMI clock control, UTCL1 fault/retry/PRT status, RB-to-GLX client-ID mapping, XNACK-per-VMID bits, spare/debug/no-fill controls, and CC/RMI redundancy mask fields.
- `GCR_PIO_CNTL` and `GCR_PIO_DATA` define an indirect PIO-style control/data path with index, done/reset, response tag, response done, ready, and 32-bit data fields.
- PMM fields expose PMM disable, ABIT force/timer flush controls, interrupt priority/disable/pending state, flush progress/done/error state, timer-running state, and CDC in-progress status.
- UTCL1 fields expose cache/client bypasses, forced invalidation, page-size encodings, ALOG mode/filter/interrupt/clean/idle controls, and status bits for hit-path, miss-handler, invalidation, pending UTCL2 request/return, XNACK return, and range invalidation.
- GCMC/GCUTCL2 shared VM fields cover MMIO base/limit/enable, VGA hole, top-of-DRAM/TOM2, framebuffer offset and locations, default system aperture address, steering, PF/VF virtualization reset and active function ID, cacheable DRAM/local sysmem/local FB apertures, APT controls, local FB lock, memory light-sleep timing, clock-gating overrides, harvest bypass groups, group return-fault status, and no-allocate controls.
- GCVM L2 page-fault decoder fields define L2 cache enable/fragment/endian/cache-size/update modes, invalidate controls, busy/parity/fault status, dummy-page fault controls and addresses, protection-fault controls/status/address/default-address registers, identity aperture/physical-offset registers, bank select/reserved client-ID controls, cache parity injection/checking, PTE cache dump control/readback, walker throttle/fetch limits, credit-safety registers, and GCR client controls.
- GC ATC L2 fields define translation request counts, cache invalidate mode, default-page behavior, fragment sizes, bank selection, cached VA/PA dump data, status/parity info, clock-gating/memory light-sleep controls, and SDP port clock-enable/receive fields.
- GCL2TLB and GCUTC fields cover TLB status plus GPUVA/VMID translation-assist request and response registers, including address fragments, VMID/VFID/VF/GPA flags, permissions, client ID, request, response permissions, fragment size, snoop/SPA/IO/TMZ/no-PTE/MTYPE/MEMLOG/NACK/no-allocate, and ACK.
- GCVM virtual-context fields define `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, each with the same layout for context enable, page-table depth/block size, retry controls, and protection-fault interrupt/default behavior for range, dummy page, PDE0, valid, read, write, execute, and secure faults.
- GCVM invalidate-engine fields define context-disable bits for contexts 0-15, semaphore registers for engines 0-17, request registers for engines 0-17, ack registers for engines 0-17, and complete address-range LO/HI field pairs for engines 0 and 1.

## Control Flow

There is no executable control flow in this chunk. The generated text order is the only local structure:

1. Comment headings identify a register or address block.
2. Shift macros for that register appear first.
3. Mask macros for the same fields follow.
4. Repeated hardware instances use duplicated macro schemas with numbered register prefixes, such as `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` and `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG17_REQ`.

The consuming control flow lives outside this header. Typical AMDGPU code includes this shift/mask header with `gc_11_0_3_offset.h`, then uses token-pasting register helpers to read, write, update, or poll individual bitfields.

## State And Data Effects

This chunk has no mutable software state. Its compile-time state is the set of global preprocessor symbols it adds to each translation unit that includes it.

When used by callers, these constants can affect substantial GPU hardware state:

- RMI flush and VMID-invalidation scoreboard behavior, including progress/done flags and forced-completion timer settings.
- Crossbar arbitration and RMI clock-gating behavior.
- GCR PIO request/response state and PMM flush/timer/interrupt state.
- UTCL1 cache bypass, forced invalidation, page-size, activity-log, and busy/XNACK status handling.
- GCVM/GCMC memory aperture layout, framebuffer aperture, system aperture, VF/PF virtualization state, and no-allocate behavior.
- GCVM L2 cache, page-table walker, protection-fault, parity, invalidation, PTE cache dump, identity mapping, and credit-safety behavior.
- Per-context page-table and protection-fault policy for VM contexts 0-15.
- Invalidate-engine semaphore, request, ack, and address-range programming for VMID/page-table invalidations.

Many fields are status-only or diagnostic by name, but the header does not encode access permissions, reset values, write-one-to-clear behavior, or sequencing rules. Those contracts must come from hardware documentation or the calling driver logic.

## Dependencies

- The matching offset/base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`; this chunk cannot identify absolute MMIO addresses by itself.
- Direct consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, all of which include `gc/gc_11_0_3_sh_mask.h`.
- AMDGPU register helper macros outside this chunk must combine register offsets, base indices, shifts, and masks correctly. This file only supplies field positions.
- The generated symbol spelling is part of the API. Token-pasting users depend on exact register names, field names, the `__SHIFT` suffix, and the `_MASK` suffix.
- Semantic interpretation of multibit fields such as flush type, page-table depth, page-table block size, fragment size, VMID/VFID, protection-fault policy, MTYPE, NACK, cache modes, and bank/cache/assoc selectors is not defined in this slice.

## Risks And Invariants

- Shift/mask pairs must remain coherent. A wrong shift or mask can compile cleanly while causing read-modify-write helpers to corrupt adjacent hardware fields.
- The chunk ends on a register heading only: `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32` has no field macros in this range. Any completeness check for invalidate-engine address-range support must continue into the next chunk.
- Repeated GCVM context and invalidate-engine schemas are highly copy-patterned. A single generator drift in one context or engine could look syntactically valid but alter one VM context or invalidate engine differently from its peers.
- Context fault-control fields are security and stability sensitive. Incorrect default-vs-interrupt settings for read, write, execute, secure, valid, range, dummy-page, or PDE0 faults can change whether faults are surfaced, retried, or mapped to defaults.
- Invalidation request fields are ordering-sensitive in consumers. Misusing `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L1/L2/PDE invalidation bits, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, or `INVALIDATE_4K_PAGES_ONLY` can leave stale translations or clear/report faults unexpectedly.
- Address-aperture and framebuffer-location fields are broad masks over physical/logical address fragments. Wrong shifts or units in callers can remap GPU memory windows even though the macro use compiles.
- Reserved fields appear in several registers, such as PMM and UTCL1 controls/status. Callers should preserve reserved bits unless an external hardware contract says otherwise.
- Several fields have side-effect-like names such as force flush, reset, force invalidate, force parity mismatch, cache dump enable, semaphore, update, request, and ack. The generated header does not protect callers from writing them at unsafe times.

## Unresolved Cross-Chunk References

- Lines before 12217 contain earlier RMI formatter fields and the surrounding file header/include guard. This chunk starts at a complete `RMI_SCOREBOARD_CNTL` block but not at the beginning of the generated header.
- Lines after 14602 contain the field macros for `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`, the remaining invalidate-engine address-range registers, and any later GC 11.0.3 field definitions.
- Register offsets, base indices, and address-block base addresses are outside this shift/mask chunk.
- Call sites that decide which fields are read, written, updated, or polled are outside this chunk, primarily in AMDGPU GC/GFXHUB/IMU code for GC 11.0.3.
- Legal values, reset defaults, access permissions, write side effects, and required programming sequences for the hardware fields are not recoverable from these macros alone.


### chunk_11bedd40ca08_0007 lines 14603-17264

# Chunk Research: chunk_11bedd40ca08_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 14603-17264

## Scope and Role

This chunk is a generated AMD GC 11.0.3 register shift/mask header slice. It exposes C preprocessor constants for bitfield positions (`__SHIFT`) and already-shifted masks (`_MASK`) used by AMDGPU code when composing, decoding, or updating GPU MMIO register values.

The range starts inside the `gc_gcvml2vcdec` address block, at the first visible fields for `GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32`, and then covers complete groups for GCVM invalidation address ranges, per-context page table bounds, VM L2/performance counters, PSP/IOMMU/MARC virtual-memory controls, shader-program resource registers, compute dispatch state, and the beginning of command processor (`gc_cppdec`) masks. It ends in the middle of `CP_RB0_CNTL`, so adjacent chunks are required for complete CP ring-buffer control coverage.

## Visible APIs and Data Definitions

The visible API is entirely macro-based. There are no functions, structs, enums, typedefs, or executable statements in this range.

- `GCVM_INVALIDATE_ENG2_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*` define invalidation address-range fields for engines 2-17. Low halves contain `S_BIT` and low logical-page-address bits; high halves contain `LOGI_PAGE_ADDR_RANGE_HI5`.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*` define base, start, and end page-table address fields. Base registers expose full 32-bit low/high page-directory entries, while start/end high registers expose 4 high logical-page-number bits.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and context-specific `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15` variants define small-fragment size, big-fragment size, and bank-select fields for per-PF/VF PTE cache behavior.
- L2 and ATC/TLB performance counter readout blocks define low/high counter fields for `GCVML2`, `GCMC_VM_L2`, `GCUTCL2`, `GC_ATC_L2`, and `GCL2TLB`. Some high registers pack `COUNTER_HI` with a `COMPARE_VALUE`.
- Performance selector/configuration blocks define `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `CNTR_MODE`, `ENABLE`, `CLEAR`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE` fields for VM L2, UTCL2, ATC L2, and GCL2TLB counters.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, and `GCUTC_TRANSLATION_FAULT_CNTL*` define VMID translation bypass/GPA mode, IOMMU enable/performance/MMIO control, default physical page address, and default IO/SPA/snoop fault behavior.
- `GCMC_VM_MARC_*` defines 16 indexed MARC regions with split base, relocation, length, and PF/VF mapping registers. Low base/reloc/length fields start at bit 12, high halves expose 20 upper bits, reloc low registers also contain enable and readonly flags, and mapping registers pack enabled VFs plus a PF enable bit.
- `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL` defines a one-bit enable field for GPUVA/VMID translation assistance.
- `SPI_SHADER_*` masks cover shader-program setup for pixel shader (`PS`), geometry shader (`GS`), hull shader (`HS`), and associated ES/LS bridge registers. These include program base low/high, checksum, `PGM_RSRC1/2/3/4`, 32 user-data slots for PS/GS/HS, user-data address pairs for GS/HS, request-control registers, user accumulators, GS meshlet dimensions, and meshlet export allocation.
- `COMPUTE_*` masks cover compute dispatch and kernel state: dispatch initiator flags, dimensions/start/restart/thread counts, pipeline/perf enable bits, program and dispatch packet addresses, scratch base, resource registers, VMID, resource limits, destination/static thread management per shader engine, temporary-ring sizing, thread trace enable, dispatch IDs, request control, accumulators, program resource 3, DDID, checksum, dispatch interleave, relaunch, wave restore address, user data 0-15, dispatch tunnel/end, and reserved/nowhere data registers.
- `gc_cppdec` begins at `CP_CU_MASK_ADDR_LO` and includes CU mask address/control, EOP queue wait timing, CPC MGCG sync timing, CPC interrupt info/address/PASID, virtualization status, CP graphics error bits, CPG/CPC/CPF UTCL1 controls, AQL SMM status, ring buffer base registers, and the first half of `CP_RB0_CNTL`.

Each register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the shifted mask to apply to a 32-bit register value.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants into driver code. At runtime, consumers typically use them through AMDGPU register helper macros to:

- extract fields from an MMIO register with mask-and-shift operations;
- compose register values from validated field values;
- update one field while preserving unrelated register bits;
- poll status bits or clear/enable control bits according to hardware sequencing implemented elsewhere.

The implied runtime flows are outside this header. VM code may program page-table base/start/end ranges, per-VMID translation behavior, invalidation ranges, and IOMMU/MARC state. Perf code may configure selectors, clear or enable counters, start/stop collection, and read low/high counter pairs. Graphics and compute setup code may program shader resources, user SGPR data, dispatch dimensions, scratch/ring addresses, thread scheduling controls, and CP queue state.

## State and Hardware Semantics

The macros describe hardware register state, not software-owned storage.

- GCVM context registers represent persistent virtual-memory state: page table root addresses, legal virtual page bounds, per-context L2 fragment controls, VMID translation bypass/GPA mode, IOMMU enablement, fault-default physical page handling, and MARC remap regions.
- Invalidation range registers define the address bounds used by VM invalidate engines. Their matching acknowledge/control registers are mostly outside this chunk, so this slice does not show the full invalidate protocol.
- Performance counter registers contain live or latched hardware counter state plus configuration state. Several families repeat the same layout: selection fields choose event ranges, mode fields choose counting/comparison behavior, result-control fields select counters and define trigger/clear/stop behavior, and readout registers expose counter low/high halves.
- Shader resource registers encode GPU execution resources and behavior: VGPR/SGPR counts, priority, float/IEEE/debug modes, scratch and trap enablement, exception masks, LDS/shared VGPR sizing, CU enable masks, wave limits, instruction prefetch size, and trap/image-operation flags.
- User-data and accumulator registers are opaque 32-bit payload/contribution fields consumed by shader stages or compute kernels according to the command stream ABI.
- Compute dispatch registers represent persistent per-dispatch and per-kernel state: launch dimensions, workgroup/thread counts, dispatch packet/scratch/program addresses, static thread allocation by shader engine, VMID, TMPRING size, relaunch state, and request throttling/grouping policy.
- CP/CPC/CPF registers expose command processor and micro-engine state: interrupt address/PASID metadata, virtualization status, UTCL1 cache/TLB behavior, error-source bits for graphics pipeline clients, and ring-buffer control/base state.

Many fields are one-bit controls with possible side effects (`ENABLE`, `CLEAR`, `INVALIDATE`, `DROP_MODE`, `FORCE_SNOOP`, `IGNORE_PTE_PERMISSION`, `FORCE_NO_EXE`, `RB_EXE`, `KMD_QUEUE`). The header supplies bit positions only; write ordering, reset values, legal values, and side effects must be resolved from call sites or the hardware programming guide.

## Dependencies

- This slice depends on the rest of `gc_11_0_3_sh_mask.h` for complete register families. The first visible register group is missing its comment/header line from the previous chunk, and the final `CP_RB0_CNTL` group continues after this range.
- Consumers need the paired GC 11.0.3 address/header definitions, usually the generated `_d.h` or equivalent register-offset headers in the same ASIC register tree. This `_sh_mask` file only defines fields, not MMIO addresses.
- Driver code typically consumes these masks through AMDGPU/DRM register helpers and packet-building code rather than by including this file as a standalone API.
- Correct interpretation depends on GCVM, UTCL2, ATC L2, shader (`SPI`), compute, and command processor hardware specifications. Numeric masks do not encode value enums, legal ranges, sequencing constraints, or register access restrictions.
- Several repeated families depend on index agreement with hardware instances: VM contexts 0-15, MARC regions 0-15, invalidate engines 0-17 across adjacent chunks, shader-engine static thread-management registers, and ring-buffer variants.

## Risks and Invariants

- Shift/mask constants are low-level hardware ABI. A one-bit error can corrupt address translation, invalidate the wrong VM range, misprogram shader resources, miscount performance events, or break command processor ring setup.
- Address-like fields omit low bits in several places (`ADDR_LO` at bit 2, MARC base/reloc/length low fields at bit 12, shader/compute high halves with limited masks). Callers must respect the implied alignment and split-address layout.
- Context and engine families are repetitive but not interchangeable. Code generation or manual use must keep the numeric suffix aligned with the intended VM context, invalidate engine, MARC region, shader stage, or shader engine.
- Performance counter clear/enable/start/stop fields are adjacent to selector fields. Incorrect read-modify-write handling can accidentally clear counters, leave all counters enabled, or stop collection on saturation unexpectedly.
- Security-sensitive fields appear in this chunk: IOMMU enablement, translation bypass by VMID, GPA mode, fault default address attributes, MARC readonly/enable flags, CP PASID bypass, TMZ ring controls, `IGNORE_PTE_PERMISSION`, and `FORCE_NO_EXE`. Misuse can affect isolation or memory-access permission behavior.
- Shader resource fields have implicit range constraints that are not represented by macros. Callers must validate VGPR/SGPR counts, LDS sizes, user SGPR counts, exception masks, wave limits, CU masks, and shared VGPR counts before composing register values.
- `CP_GFX_ERROR` is a dense error-source bitmap with reserved gaps. Consumers must avoid treating it as a contiguous enum and must preserve or handle reserved bits according to hardware rules.
- The range ends before the rest of `CP_RB0_CNTL` masks. Any analysis that only sees this chunk would miss fields such as `MIN_AVAILSZ`, `MIN_IB_AVAILSZ`, `CACHE_POLICY`, `RB_VOLATILE`, `RB_NO_UPDATE`, `RB_EXE`, `KMD_QUEUE`, and `RB_RPTR_WR_ENA` masks.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `//GCVM_INVALIDATE_ENG2_ADDR_RANGE_LO32` comment line, earlier invalidate engines 0-1, and the preceding invalidate acknowledge/control context for engines 0-17.
- The broader `gc_gcvml2vcdec` block began before this chunk at line 13342; earlier VM L2 control, invalidate request, and acknowledge definitions are outside this range.
- The following chunk continues `CP_RB0_CNTL` after `RB_NON_PRIV_MASK` and then defines related `CP_RB_CNTL`, read-pointer write/address, buffer-size masks, and later command processor registers.
- Address definitions for every register named here are outside this `_sh_mask` slice and must be paired from GC 11.0.3 register address headers for actual MMIO access.
- Runtime sequencing, locking, validation, and polling behavior for VM invalidation, IOMMU/MARC setup, performance collection, shader dispatch, compute launch, CP interrupt/error handling, and ring-buffer programming are implemented in AMDGPU call sites outside this generated header.


### chunk_a030af384069_0008 lines 17265-19702

# Chunk Research: chunk_a030af384069_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 17265-19702

## Scope

This chunk is a generated-style AMD GC 11.0.3 register shift/mask header segment. It contains only preprocessor constants of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; it defines no functions, structs, enums, storage, or runtime logic. These macros are the bitfield API used by AMDGPU/KFD code to compose, test, or clear 32-bit MMIO register values and MQD image fields.

The range begins mid-register with the trailing masks for `CP_RB0_CNTL` and then covers a large Command Processor block, a smaller Shader Processor Interpolator block, and the beginning of the compute HQD decoder block. The range ends partway through `CP_HQD_DEQUEUE_REQUEST`, before that register's masks appear.

## APIs And Register Groups

The public interface is entirely macro names. Callers combine `*_MASK` and `*__SHIFT` constants with plain C bit operations, often alongside register address macros from `gc_11_0_3_offset.h` and MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or MQD structure field assignments.

Major API groups in this chunk:

- Ring-buffer and graphics CP queue setup: `CP_RB_CNTL`, `CP_RB_RPTR_WR`, `CP_RB*_RPTR_ADDR`, `CP_RB*_WPTR`, `CP_RB*_BASE_HI`, `CP_RB*_BUFSZ_MASK`, `CP_RB*_ACTIVE`, `CP_RB_STATUS`, and `CP_RB_DOORBELL_*`.
- CP interrupt control/status: global `CP_INT_CNTL`/`CP_INT_STATUS`, ring-specific `CP_INT_CNTL_RING0/1` and `CP_INT_STATUS_RING0/1`, ME pipe interrupt controls/status for ME1/ME2 pipe 0-3, `CPC_INT_CNTL`/`CPC_INT_STATUS`, `CP_ME_F32_INTERRUPT`, `CP_PFP_F32_INTERRUPT`, and `CP_MEC{1,2}_F32_INTERRUPT` plus matching disable masks.
- CP scheduling and priority controls: `CP_ME*_PIPE_PRIORITY_CNTS`, per-pipe priority registers, `CP_RING_PRIORITY_CNTS`, `CP_PROCESS_QUANTUM`, `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_MAX_DRAW_COUNT`, and IQ wait-time registers.
- CP error, debug, ECC, and UTCL1 reporting: `CP_FATAL_ERROR`, `CP_ECC_FIRSTOCCURRENCE*`, `GB_EDC_MODE`, `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CPG_UTCL1_*`, `CPC_UTCL1_*`, `CPF_UTCL1_STATUS`, and `CP_HPD_UTCL1_*`.
- Suspend/resume, preemption, and context-save support: `CP_VMID_RESET`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CPC_SUSPEND_CTX_SAVE_*`, `CP_SUSPEND_RESUME_REQ`, `CP_SUSPEND_CNTL`, and `SPI_COMPUTE_WF_CTX_SAVE`.
- DDID, HPD, and graphics HQD controls: `CPC_DDID_*`, `CP_DDID_*`, `CP_GFX_DDID_*`, `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, and `CP_GFX_HQD_*`.
- DMA watchpoints and trap status: `CP_DMA_WATCH0..3_ADDR_{LO,HI}`, `CP_DMA_WATCH0..3_MASK`, `CP_DMA_WATCH0..3_CNTL`, and `CP_DMA_WATCH_STAT*`.
- Miscellaneous CP control/status: `GC_PRIV_MODE`, `CP_PWR_CNTL`, `CP_PQ_WPTR_POLL_CNTL*`, jump-table status, busy hysteresis registers, soft reset, SDMA crossbar/handshake fields, timestamp offsets, and CP soft-disable/reset controls.
- Address block transition at line 19387 into `gc_spipdec`: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_0/1`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_USER_ACCUM_VMID_CNTL`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_QUEUE_RESET`, and `SPI_COMPUTE_WF_CTX_SAVE`.
- Address block transition at line 19483 into `gc_cpphqddec`: `CP_HPD_UTCL1_*`, `CP_MQD_BASE_ADDR*`, `CP_HQD_ACTIVE`, `CP_HQD_VMID`, `CP_HQD_PERSISTENT_STATE`, `CP_HQD_*_PRIORITY`, `CP_HQD_QUANTUM`, `CP_HQD_PQ_*`, `CP_HQD_IB_*`, `CP_HQD_IQ_TIMER`, `CP_HQD_IQ_RPTR`, and the first four `CP_HQD_DEQUEUE_REQUEST` shift macros.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is in downstream driver code that reads a register or MQD field, masks out a bit range, shifts in a new encoded value, and writes the result back. The macros in this chunk therefore influence control flow indirectly by defining which hardware bits enable interrupts, queue execution, doorbells, preemption, dequeue requests, soft reset, suspend/resume, debug traps, and fault reporting.

Representative downstream patterns visible in the tree include KFD MQD managers using `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__NO_UPDATE_RPTR_MASK`, `CP_HQD_PQ_CONTROL__SLOT_BASED_WPTR__SHIFT`, `CP_HQD_PQ_CONTROL__QUEUE_FULL_EN__SHIFT`, `CP_HQD_PQ_CONTROL__PRIV_STATE__SHIFT`, and `CP_HQD_PQ_CONTROL__KMD_QUEUE__SHIFT` to construct queue descriptors. AMDGPU graphics code also references HQD and CP interrupt registers through offset macros and MMIO accessors. This header does not decide when those operations happen.

## State Modeled

The macros describe hardware-visible state rather than C state:

- Queue/ring state: ring buffer size/block size, read/write pointers, report addresses, queue VMID/VQID, active/busy flags, execution enable/disable bits, queue fullness/empty status, and kernel/non-privileged queue attributes.
- Doorbell state: doorbell offsets, enable/hit/clear bits, scheduler hit/source bits, lower/upper doorbell ranges, and per-queue or master clear controls.
- Interrupt state: enable and status bits for resume/suspend, DMA watch, VM doorbell writes, ECC, GPF, polling timeouts, busy/empty/idle transitions, privilege/opcode errors, timestamp, reserved-bit errors, generic interrupts, EOP/TCL1/F32 interrupts, and CPC queue/cmp/UTCL1 events.
- VM and security state: VMID mappings, VMID reset/preempt/status, TMZ-related fields, privilege state, memory-controller privilege mode, and debug/trap per-VMID controls.
- Error/debug state: fatal error latches, ECC first occurrence metadata, UTCL1 fault/retry/PRT reporting, DMA watchpoint metadata, debug mux/control fields, jump-table loaded/write-mask status, and busy hysteresis counters.
- Scheduling/preemption state: priority counters, pipe/ring priorities, processing quantum, wait timers, compute context save/suspend controls, queue relaunch/restore/switch-QoS fields, and HPD/HQD dequeue/timer controls.
- Address-bearing state: multiple low/high base or report addresses with low-bit alignment encoded in the masks, such as `*_ADDR` fields shifted by 2 or 3 bits and high fields commonly masked to 16 bits.

## Dependencies

This chunk depends on consumers knowing the corresponding register addresses and access mechanisms. The address definitions are not in this file segment; they are supplied by sibling offset/default headers such as `gc_11_0_3_offset.h` and by SOC15 register access helpers elsewhere in AMDGPU.

It also depends on local naming conventions generated across ASIC families. The same macro names are reused by multiple `gfx_v*` and `kfd_mqd_manager_v*` implementations, so the exact field layout selected at compile time is controlled by which ASIC-specific header is included. For GC 11.0.3 users, direct includes were visible in files such as `amdgpu/gfx_v11_0_3.c`, `amdgpu/gfxhub_v3_0_3.c`, and `amdgpu/imu_v11_0_3.c`.

The `CP_HQD_PQ_CONTROL` and related HQD macros are especially coupled to MQD layouts and queue management code. Consumers write them into MQD memory images as well as hardware registers; incorrect shifts or masks would affect both programmed descriptors and direct register access.

## Risks And Edge Cases

- Boundary truncation: line 17265 starts after the `CP_RB0_CNTL` shift definitions and earlier masks, so this chunk alone cannot fully document `CP_RB0_CNTL`. Line 19702 ends before the `CP_HQD_DEQUEUE_REQUEST` masks, leaving that register incomplete here.
- Address alignment assumptions are encoded in masks and shifts. Fields such as `*_RPTR_ADDR`, `*_BASE_ADDR`, and `*_WPTR_POLL_ADDR` omit low bits; callers must pass appropriately aligned addresses before shifting/masking.
- Wide all-bit masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on normal unsigned 32-bit register handling by callers. Misusing them with signed arithmetic could produce incorrect comparisons or warnings.
- Some registers are write-control or status-latch oriented, such as interrupt status, doorbell clear, soft reset, suspend, DMA watch status, and dequeue request fields. The header does not encode read/clear/write-one semantics; consumers need hardware documentation or established driver patterns.
- Cross-family macro reuse can hide layout drift. Similar names exist for older GFX/GC generations, but fields such as TMZ, QoS, tunnel dispatch, and HPD/HQD controls are generation-sensitive.
- Several fields are reserved-like or opaque (`RSVD*`, generic interrupts, debug muxes, CAM data, DDID controls). This chunk provides bit positions but no semantic contract beyond names.

## Unresolved Cross-Chunk References

- `CP_RB0_CNTL` is split across the previous chunk and this chunk. This chunk includes masks from `MIN_AVAILSZ_MASK` through `RB_RPTR_WR_ENA_MASK` but not the register comment or shift definitions.
- The base address block before `gc_spipdec` likely starts before line 17265. The chunk contains many CP register fields but not the address-block header naming that region.
- `CP_HQD_DEQUEUE_REQUEST` continues after line 19702. This chunk includes only `DEQUEUE_REQ`, `IQ_REQ_PEND`, `DEQUEUE_INT`, and `IQ_REQ_PEND_EN` shift definitions; its masks and any later fields must be resolved from the next chunk.
- The actual numeric `mm*` register offsets, default reset values, and register access helper definitions are outside this chunk.
- Hardware meaning for many encoded values, such as priority levels, cache policies, quantum scales, retry/interrupt types, and debug mux selections, is not derivable from this mask header alone.


### chunk_7295070e136e_0009 lines 19703-22217

# Chunk Research: chunk_7295070e136e_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 19703-22217

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header segment. It contains 2,154 preprocessor definitions: 1,076 `__SHIFT` macros and 1,078 `_MASK` macros. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The slice begins inside the `CP_HQD_DEQUEUE_REQUEST` register definition, continues through CP HQD/MQD queue and EOP fields, then covers address blocks `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, `gc_gusdec`, and the start of `gc_gfxdec0`. It ends inside the `PA_SC_VPORT_SCISSOR_10_TL` register field set.

## APIs And Data Defined

- The public API is the macro naming contract `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these constants with matching register address macros from GC 11.0.3 address headers and AMDGPU register helper macros.
- CP/HQD coverage includes DMA/AQL/EOP offload controls, semaphore/message fields, atomic pre-operation payload registers, HQ scheduler/status/control fields, MQD control, EOP base/control/read/write pointers, context-save base/size/offset fields, GDS resource state, HQD error bits, AQL controls, queue write pointers, suspend state offsets, DDID counters, and dequeue status.
- `gc_tcpdec` defines four TCP watchpoint triples: `TCP_WATCH[0-3]_ADDR_H`, `TCP_WATCH[0-3]_ADDR_L`, and `TCP_WATCH[0-3]_CNTL`, exposing address and watch-control fields.
- `gc_gdspdec` defines GDS VMID base/size registers for VMIDs 0-15, GWS and OA ownership/resource registers per VMID, GWS reset bitmaps for resources 0-63, single-resource reset selectors, compute max wave ID, OA reset masks/selectors, CS/GFX context-switch status and counters, shader-stage context-switch counters, and GDS memory clean state.
- `gc_rasdec` defines RAS signature control/mask and signature payload macros for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- `gc_gusdec` defines GUS IO and DRAM QoS/arbitration knobs: combine flush controls, read/write priority age rates, age coefficients, queuing, fixed priority, urgency coefficients/modes, quantum priority tables, group burst controls, SDP arbitration/VC/credit/tag/VCC/VCD reserves, miscellaneous controls, latency sampling, error status, SDP backdoor credits, SDP enable, and L1 channel/SA counters.
- `gc_gfxdec0` begins with depth-buffer, scissor, coherent destination, texture address, color target, and viewport state. Visible groups include `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, depth/stencil/HTILE base and format registers, DB RMI L2 policy controls, `TA_BC_BASE_ADDR`, coherent destination bases, screen/window/clip/scissor/edge-rule fields, `CB_TARGET_MASK`, `CB_SHADER_MASK`, generic scissors, and viewport scissor pairs 0-9 plus the top-left fields of viewport scissor 10.

## Control Flow

There is no local control flow. This header contributes compile-time constants only.

Runtime control flow lives in AMDGPU GC 11.0.3 code that includes this header, notably `amdgpu/imu_v11_0_3.c`, `amdgpu/gfxhub_v3_0_3.c`, and `amdgpu/gfx_v11_0_3.c`. Those files choose when to read, write, or update hardware registers; this chunk only supplies the bit positions and masks used to isolate fields.

## State And Data Effects

- The chunk has no software state and performs no mutations by itself.
- CP/HQD/MQD macros indirectly affect compute queue scheduling, dequeue/suspend behavior, context save/restore layout, EOP handling, semaphore/message handling, queue error reporting, and AQL/packet pointer state when used by register writes.
- TCP watch macros indirectly affect texture/cache watchpoint address matching and control.
- GDS macros indirectly affect per-VMID GDS/GWS/OA allocation, global wave-sync resource resets, OA pipe resets, context-switch counters, and GDS memory-clean sequencing.
- RAS macros expose signature collection and masking state for reliability/error-detection flows.
- GUS macros indirectly affect IO/DRAM arbitration, priority aging, urgency, credits, backdoor credit programming, latency sampling, error reporting, and L1 traffic counters.
- DB/PA/CB macros indirectly affect depth/stencil compression, clear/copy/decompress paths, HTILE and Z/S memory bases, L2 cache policy, render target write masks, scissor/clip rectangles, viewport scissors, edge rules, and coherent destination base programming.

## Dependencies

- The shift/mask definitions depend on matching GC 11.0.3 register address definitions elsewhere in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`; this file does not define MMIO offsets.
- Consumers depend on AMDGPU register helper conventions that pair these macros with generated register lists and address macros. The macro names are intentionally global C preprocessor symbols.
- The chunk assumes 32-bit register fields and preserves `L`-suffixed hexadecimal masks such as `0xFFFFFFFFL` and `0x80000000L`.
- Many field families are repeated across AMD GC generations, but bit layouts are ASIC-specific. The visible GC 11.0.3 layout should not be substituted with similar-looking `gc_11_0_0`, `gc_11_5_0`, or older GCA/GC headers without checking the generated source data.
- The address-block comments are metadata for human/generated organization only; they do not create namespaces or affect preprocessing.

## Risks And Invariants

- Bitfield integrity is the core invariant. Each `_MASK` must match its corresponding `__SHIFT` and hardware field width; an incorrect mask can silently overwrite neighboring hardware state in read/modify/write paths.
- Chunk boundary risk: lines 19703-19708 are the tail of `CP_HQD_DEQUEUE_REQUEST`; its comment and first shift definitions are before this chunk.
- Chunk boundary risk: line 22217 ends after `PA_SC_VPORT_SCISSOR_10_TL__TL_X_MASK`; the remaining `PA_SC_VPORT_SCISSOR_10_TL` masks and subsequent viewport scissor registers are outside this chunk.
- Repeated indexed patterns are easy to corrupt mechanically. Examples include VMID 0-15 GDS base/size/GWS/OA definitions, GWS resources 0-63, TCP watch 0-3, GUS priority quantum tables, L1 channel/SA counters, cliprect 0-3 pairs, and viewport scissor pairs.
- Reserved and `UNUSED` fields are still part of the ABI-like register layout. Dropping them can change how generated helper code preserves reserved bits or validates full-register masks.
- Macros for high bits use signed-looking long constants on some platforms, but this generated kernel header expects the existing `L` suffix and mask style. Type-normalization rewrites could alter preprocessor arithmetic or warning behavior.
- Because the symbols are not C namespaced, including multiple ASIC generation mask headers in the same translation unit can cause macro redefinition conflicts if build structure is wrong.

## Unresolved Cross-Chunk References

- The start of `CP_HQD_DEQUEUE_REQUEST` and the immediately preceding CP HQD IQ timer/read-pointer context are before line 19703.
- The rest of `PA_SC_VPORT_SCISSOR_10_TL`, `PA_SC_VPORT_SCISSOR_10_BR`, and viewport scissors 11+ are after line 22217.
- The file-level license, include guard opening, and earlier address blocks are outside this chunk.
- Matching register address macros and any generated register-list tables are outside this line range, so this report cannot map the field macros to concrete MMIO offsets.
- Actual runtime programming sequences, ordering requirements, lock/context constraints, and hardware validation are in AMDGPU driver code and silicon documentation outside this generated header slice.


### chunk_001326465e4d_0010 lines 22218-24666

# Chunk Research: chunk_001326465e4d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 22218-24666

## Scope

This chunk is a middle slice of the generated GC 11.0.3 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,165 `#define` entries for bit positions and masks. The naming convention is consistent with AMD generated register headers: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed bit mask for that field. Consumers pair these definitions with matching register address constants from `gc_11_0_3_offset.h`.

## APIs And Data Defined

The chunk exports compile-time field metadata for a large group of graphics pipeline registers:

- Viewport/scissor and depth range fields: the slice starts inside `PA_SC_VPORT_SCISSOR_10_TL` and continues through scissor registers 10-15, viewport Z min/max registers 0-15, 16 sets of viewport scale/offset registers, point radius/size/cull radius registers, and user clip planes `PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`.
- Rasterization, screen, and primitive assembly fields: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_RATE_CNTL`, `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_DMA_BASE*`, `VGT_DRAW_INITIATOR`, `VGT_EVENT_ADDRESS_REG`, `GE_MAX_OUTPUT_PER_SUBGROUP`, `PA_SU_SC_MODE_CNTL`, line stipple registers, primitive filter registers, small primitive filter control, `PA_CL_NGG_CNTL`, and the first shift entries for `PA_SU_OVER_RASTERIZATION_CNTL`.
- Context and command processor fields: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, and `CONTEXT_RESERVED_REG0/1`.
- Variable-rate shading and rate feedback fields: `PA_SC_VRS_OVERRIDE_CNTL`, `PA_SC_VRS_RATE_FEEDBACK_BASE`, `PA_SC_VRS_RATE_FEEDBACK_BASE_EXT`, `PA_SC_VRS_RATE_FEEDBACK_SIZE_XY`, `PA_SC_VRS_RATE_CACHE_CNTL`, `PA_SC_VRS_RATE_BASE`, `PA_SC_VRS_RATE_BASE_EXT`, and `PA_SC_VRS_RATE_SIZE_XY`.
- Color, blend, depth, and stencil fields: `CB_RMI_GL2_CACHE_CONTROL`, blend constants `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_FDCC_CONTROL`, `CB_COVERAGE_OUT_CONTROL`, `DB_STENCIL_CONTROL`, front/back stencil ref/mask pairs, `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Shader input and interpolation fields: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, temporary ring size, scratch base low/high, and shader index/position/Z/color format registers.
- Clip and vertex transform fields: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, and `PA_CL_NANINF_CNTL`.

Several families are intentionally repeated by instance number. Examples include 16 viewport Z ranges, 16 viewport transform register sets, 32 pixel shader input controls, 8 MRT blend optimization blocks, and 8 color blend control blocks. The repeated layouts are part of the macro API because driver code and generated register tables often rely on exact instance suffixes.

## Control Flow

There is no runtime control flow in this chunk. The visible macros affect control flow indirectly by allowing driver code to assemble register values and decode register state with standard bitfield helpers.

Typical consuming flow:

1. GC 11.0.3 implementation files include `gc_11_0_3_offset.h` for register addresses and `gc_11_0_3_sh_mask.h` for field masks/shifts.
2. Code builds values with helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions.
3. The resulting values are written to MMIO registers or read back from hardware state.

Within this range, the visible constants primarily describe graphics state programming rather than scheduling logic: viewport/scissor setup, raster configuration, VRS setup, pixel shader input routing, interpolation, blend state, depth/stencil state, clipping, vertex transform behavior, primitive filtering, and NGG vertex reuse fields.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for state that is mutable in the GPU hardware:

- PA/SC/CL/SU registers control rasterization, viewport/scissor transforms, clipping, primitive filtering, line stipple, over-rasterization, and NGG-facing setup state.
- SPI registers control shader input enable/address masks, pixel shader interpolation, barycentric selection, scratch and temporary ring sizing, and shader output format interpretation.
- CB/SX/DB registers control color blending, downconversion, compression/cache behavior, coverage output, stencil, depth, EQAA, and shader-driven depth/export behavior.
- CP context registers identify current pipe, ring, VMID, performance counter context, and reserved context storage.
- VRS registers control override modes, rate image base/size, feedback base/size, and rate-cache behavior.

Because all data is compile-time macro data, errors do not create local memory corruption in this file. The failure mode is hardware state misprogramming in consumers: a wrong bit position or mask can cause the driver to preserve, clear, or set the wrong hardware field.

## Dependencies

- Direct GC 11.0.3 C consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`; each includes both `gc/gc_11_0_3_offset.h` and `gc/gc_11_0_3_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, supplies the `mm...` register-address constants. This chunk only supplies field shifts and masks.
- Register access depends on common AMDGPU register helpers and token-pasting field helpers that expect exact macro names with `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- The constants are generated ASIC contract data. Similar register families appear in other GC generations such as `gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, `gc_11_5_0_sh_mask.h`, and `gc_12_*_sh_mask.h`, but the GC 11.0.3 values must be treated as their own hardware-specific map.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong mask or shift can silently program an unrelated field in a hardware register.
- Macro spelling is an API. Token-pasting consumers and generated register lists can fail to compile if a register or field macro is renamed even when the value is unchanged.
- Repeated instance blocks must remain aligned. `SPI_PS_INPUT_CNTL_0` through `31`, `CB_BLEND0_CONTROL` through `7`, and viewport registers must keep their instance suffixes and matching field layout; a copy/paste error across instances would compile but affect the wrong shader input, target, or viewport.
- Some masks cover full 32-bit values, for example viewport Z and many scalar register payload fields. Consumers must not assume every field is a narrow bitfield.
- The slice starts and ends mid-register-group. Chunk-local completeness checks must account for missing lines just outside the requested range.
- This file is generated-style data. Manual edits risk diverging from the authoritative hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `PA_SC_VPORT_SCISSOR_10_TL` heading and its `TL_X` and `TL_Y` shift definitions at lines 22215-22217. This chunk starts at the remaining shift and mask entries for the same register.
- Lines after this chunk complete `PA_SU_OVER_RASTERIZATION_CNTL`, adding `DISCARD_0_AREA_RECTANGLES`, `USE_PROVOKING_ZW`, and all visible masks for that register at lines 24667-24673, then continue into `PA_STEREO_CNTL`.
- The full header's include guard, earlier GC register field groups, later field groups, and closing `#endif` are outside this chunk.
- The matching register offsets and any base-index information are outside this file in `gc_11_0_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- The actual programming paths for viewport, blend, VRS, SPI input, depth/stencil, and primitive setup state are outside this chunk. The three GC 11.0.3 C files include the header, but the specific graphics-state macros in this range are not directly referenced by name in the limited consumer search performed for this chunk.


### chunk_0c584d92621c_0011 lines 24667-27060

# Chunk Research: chunk_0c584d92621c_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 24667-27060

## Scope

This chunk is a generated-style AMD GC 11.0.3 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, enums, variables, executable statements, or local algorithms in this range.

The visible API is the macro set used by AMDGPU graphics code to pack and unpack fields in GC hardware registers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted register mask.

The chunk starts inside `PA_SU_OVER_RASTERIZATION_CNTL`, after earlier fields for that register were already defined, and ends inside `SQ_SHADER_TMA_HI`, before its mask definitions are visible.

## API Surface

The first part continues graphics pipeline, primitive assembly, rasterization, depth, and shader-stage state fields:

- `PA_*` and `PA_SC_*` rasterizer/scissor/viewport-related controls: stereo controls, VRS combiners, point and line sizing, line stipple, MSAA mode, scan conversion walk control, centroid priority, anti-alias sample locations, sample masks, conservative rasterization, NGG mode control, binner controls, and shader-control wave-break fields.
- `VGT_*` and `GE_*` front-end/geometry/tessellation controls: DMA index format and size fields, primitive ID enable/reset, event initiator fields, draw payload enables, ESGS ring item size, streamout opaque draw fields, GS max output, NGG subgroup control, tessellation distribution, shader stage enables, LS/HS config, tessellation-factor params, and GS instance count.
- `DB_*` depth-buffer fields: HTILE surface layout/metadata settings, stencil-result compare state, preload control, alpha-to-mask, and polygon offset depth-format controls.

The middle of the chunk is dominated by repeated color-buffer target definitions for `CB_COLOR0` through `CB_COLOR7`:

- `CB_COLORn_BASE` and `CB_COLORn_DCC_BASE` expose 32-bit low address chunks in 256-byte units.
- `CB_COLORn_BASE_EXT` and `CB_COLORn_DCC_BASE_EXT` expose 8-bit high address extensions.
- `CB_COLORn_VIEW` describes slice start/max and mip level.
- `CB_COLORn_INFO` describes format, number type, component swap, blend behavior, rounding, and blend optimization flags.
- `CB_COLORn_ATTRIB`, `CB_COLORn_ATTRIB2`, and `CB_COLORn_ATTRIB3` describe fragment count, FMASK/color-fetch constraints, mip0 width/height/depth, max mip, metadata layout, color swizzle mode, resource type, and DCC pipe alignment.
- `CB_COLORn_FDCC_CONTROL` exposes DCC/FDCC compression controls, block sizing, color transform, independent block flags, constant encode controls, low-compression-ratio skip, and compression disable flags.

The later address-block sections add privileged/virtual-function register views:

- `gc_pfvf_cpdec`: `CONFIG_RESERVED_REG0/1`, `CP_MEC_CNTL`, and `CP_ME_CNTL` for MEC/ME/PFP/CE pipe reset, disable, halt, step, and instruction-cache invalidation bits.
- `gc_pfvf_grbmdec`: `GRBM_GFX_CNTL` for selecting pipe, ME, VMID, queue, and context IDs; `GRBM_NOWHERE` as a full-width sink/data field.
- `gc_pfvf_padec`: PA/SC VRS surface controls, PA_SC enhance/debug/optimization controls, binner overrides and event controls, FIFO sizes, force-EOV counters, performance thresholds, trap-screen hypervisor locks, PA/PH interface sizing, PH enhancement/perf-counter/throttle controls, and additional VRS fine-rate override controls.
- `gc_pfvf_sqdec`: the start of shader-queue state, including runtime config, global SQ debug status, register FIFO levels, shader private/shared memory base/config fields, SQ debug single-step controls, and shader trap base/memory address low/high fields.

Common layouts in this chunk include 1-bit boolean flags, 2-bit event routing fields repeated every two bits, 4-bit packed sample coordinates, 8/16/32-bit data or address fields, and high-bit masks such as `0x80000000L` for control/status bits.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. AMDGPU GC implementation code includes this generated mask header together with matching register-address headers.
2. Callers build or decode register values by shifting field values with `__SHIFT` and constraining them with `_MASK`.
3. Register access helpers issue MMIO or packet-based register writes/reads elsewhere in the driver.

Hardware sequencing is implied by field names rather than implemented here. Examples include CP/MEC halt, step, reset, and I-cache invalidation bits; VGT event initiator fields; binner event mappings for flushes, perf counters, thread trace, draw done, and pipeline-stat events; color-buffer DCC/FDCC compression controls; and SQ debug/trap address controls. Correct ordering must be supplied by consumer code outside this header.

## State Model

This file owns no C state. It describes bit-level views of hardware-backed state:

- Rasterization and primitive state: over-rasterization, stereo, VRS, point/line, MSAA, sample location, conservative rasterization, centroid, and scan-converter control fields.
- Front-end and shader-stage state: VGT DMA/index/tessellation/NGG/stage-enable fields and geometry/tessellation sizing fields.
- Depth/color target state: DB HTILE, stencil compare, preload, alpha-to-mask, polygon offset, CB render-target address/view/format/compression/metadata attributes for eight color targets.
- Command processor state: CP ME/PFP/CE and MEC pipe reset/disable/halt/step/cache-invalidate controls.
- Global register-bus selection state: GRBM pipe/ME/VMID/queue/context routing.
- PA/SC binner and optimization state: binner mode, PBB controls, out-of-order controls, event routing, FIFO sizing, force-EOV limits, performance thresholds, VRS cache/surface controls, and trap-screen write locks.
- Shader queue state at the chunk tail: SQ busy/debug status, register FIFO levels, scratch/private/shared memory base/config fields, single-instruction debug controls, and shader trap address fields.

The mutable state lives in hardware registers. These macros provide constant field encodings for downstream code that mutates or observes that hardware state.

## Dependencies

Direct dependencies are limited to the C preprocessor. The macros are useful only when paired with the matching GC 11.0.3 register-offset definitions, typically in sibling `*_offset.h` or generated ASIC register headers. Downstream AMDGPU code depends on the exact macro names and bit encodings matching the ASIC register database.

The chunk also depends conceptually on hardware documentation for field semantics. This header gives bit positions and masks, but it does not define legal enum values, units for fields such as sizes or thresholds, synchronization requirements for event/flush controls, or safe programming sequences for CB/DB/PA/CP/SQ registers.

## Risks

- Boundary incompleteness: the chunk starts after the first `PA_SU_OVER_RASTERIZATION_CNTL` shift definitions and ends before `SQ_SHADER_TMA_HI__ADDR_HI_MASK`, so both boundary registers need neighboring chunks for complete per-register coverage.
- Generated repetition risk: `CB_COLOR0` through `CB_COLOR7` blocks repeat large macro patterns. A single wrong instance number, shift, or mask would be hard to detect by reading only one block and could corrupt render-target programming for a specific MRT slot.
- Address-width composition risk: CB base and DCC base fields are split into 32-bit low `BASE_256B` fields plus 8-bit `_BASE_EXT` fields. Consumers must combine these with matching address-register definitions and ASIC address granularity rules.
- Signedness risk: masks use an `L` suffix, including all-bit and high-bit values like `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`; callers should use unsigned register-width types to avoid signed conversion surprises on platforms where `long` treatment matters.
- Sequencing risk: CP halt/reset/step/cache-invalidate, DB/CB cache and compression fields, VGT event initiator fields, binner event routing, SQ debug/trap fields, and VRS flush/cache controls are hardware-sensitive. The macros do not enforce ordering, privilege constraints, or quiescence requirements.
- Reserved/ECO/debug field risk: many `PA_SC_ENHANCE*`, `PA_PH_ENHANCE`, reserved, ECO spare, and debug fields likely encode workaround or bring-up controls. Changing them without ASIC-specific guidance can alter clock gating, performance counters, flush behavior, or pipeline workarounds.
- Naming irregularity risk: `PA_CL_VRS_CNTL__EXPOSE_VRS_PIXELS_MASK__SHIFT` and corresponding `..._MASK_MASK` contain `MASK` in the field name itself. Consumers must use exact generated names rather than deriving names mechanically from human-readable field concepts.

## Unresolved Cross-Chunk References

- The previous chunk must provide the missing beginning of `PA_SU_OVER_RASTERIZATION_CNTL`, including the earlier field shifts before line 24667.
- The next chunk must provide the rest of `SQ_SHADER_TMA_HI` and the subsequent SQ shader/trap/debug register fields.
- Whole-file synthesis should correlate this mask header with the matching GC 11.0.3 offset header so each field macro can be tied to an actual register address.
- Runtime usage and safe sequencing for CP control, GRBM selection, PA/SC binner/VRS controls, CB/DB compression settings, and SQ trap/debug fields must be resolved in AMDGPU source files that consume these macros.


### chunk_bbf841fec7b0_0012 lines 27061-29650

# Chunk Research: chunk_bbf841fec7b0_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 27061-29650

## Scope

This chunk is a generated AMD GC 11.0.3 register bitfield mask/shift header segment. It contributes preprocessor macro APIs for register field packing and extraction, not executable functions. Consumers combine `*_SHIFT` and `*_MASK` definitions with register addresses from companion headers to program or decode GPU command processor, shader processor, cache, translation, power, throttling, and performance counter registers.

The first visible line, `SQ_SHADER_TMA_HI__ADDR_HI_MASK`, is the tail of a register definition that began before this chunk. The last visible register, `CP_ME_COHER_CNTL`, is incomplete at line 29650 and continues in the next chunk.

## API Surface

The public API in this chunk is a large set of `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major address blocks and register groups:

- `gc_pfonly_cpdec` at lines 27064-27173: `CP_DEBUG_2`, `CP_FETCHER_SOURCE`, and the `CP_DFY_*` diagnostic/fabric transaction interface. `CP_DFY_CNTL`, `CP_DFY_STAT`, `CP_DFY_ADDR_{HI,LO}`, `CP_DFY_DATA_0` through `CP_DFY_DATA_15`, and `CP_DFY_CMD` expose policy, memory type, write disable, LFSR reset, mode, enable, busy, burst count, target address, data payload, and command size fields.
- `gc_pfonly_cpphqddec` at lines 27176-27213: HPD/MES queue read-out queue offsets and `CP_HPD_STATUS0` queue state fields such as mapped queue, queue availability, MQD fetch, pending transfers, forced/frozen queue state, offload check, and force queue.
- `gc_pfonly_didtdec` at lines 27216-27302: DIDT indirect index/data and EDC controls, throttle controls, thresholds, stall patterns, status, overflow, and rolling power delta registers.
- `gc_pfonly_spidec` at lines 27305-27488: SPI debug controls for graphics/HP3D/compute pipes, wave stall controls, trap enable bits, reset debug disables, arbiter weights, feature controls, shader resource limits, and per-pipe/per-queue compute wavefront context save busy status.
- `gc_pfonly_tcpdec` at lines 27491-27600: TCP invalidate/status/control/credit macros. These cover busy status bits, forced hit/miss, DCC and cache behavior, ordering, ASTC tolerance, clock/power gating controls, request/miss gating, and FIFO/credit sizing.
- `gc_pfonly_gdsdec` at lines 27603-27623: GDS enhancement and OA CGPG restore fields, including memory violation reporting, interface clock gating override, VMID/MEID/PIPEID/QUEUEID, and reserved bits.
- `gc_pfonly_utcl1dec` at lines 27626-27707: UTCL1 control, invalidation request disabling, FIFO sizing, GCRD target disable, and credit-safe fields. These macros affect translation request/invalidations, duplicate/request squashing, range invalidation, fault lock control, repeaters, and target credits.
- `gc_pfonly_pmmdec` at lines 27710-27837: GCR and PMM controls. Fields include GCR work queue reductions, invalidation behavior, priority, target disabling/inactive status for SE and GL2A targets, TLB shootdown status/error, credits, and PMM interrupt/flush controls.
- `gc_pfonly_gccacdec` at lines 27840-28675: GC/SE CAC, EDC, throttle, power-break, PCC, DIDT stall pattern, hysteresis, performance counter, clock monitor, and indirect index/data definitions. This is the largest block in the chunk and includes many GC and SE CAC weight tables for IP blocks such as CP, EA, UTCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, RLC, GRBM, TA, TD, TCP, SQ, SP, LDS, SQC, CU, BCI, CB, DB, RMI, SX, UTCL1, GL1C, SPI, PC, PA, and SC.
- `gc_pfonly2_spidec` at lines 28678-28966: `SPI_RESOURCE_RESERVE_CU_0` through `SPI_RESOURCE_RESERVE_CU_15` and corresponding `SPI_RESOURCE_RESERVE_EN_CU_0` through `SPI_RESOURCE_RESERVE_EN_CU_15`. Each CU reserve register exposes VGPR, SGPR, LDS, waves, and barrier resource fields; each enable register exposes enable, type mask, and queue mask fields.
- `gc_gfxudec` at lines 28969-29650: user/gfx CP registers for EOP completion addresses/data/fences, pipeline statistics counters, scratch registers and atomic scratch operations, append/fence state, PFP/ME atomic pre-op values, ME memory read/write control, semaphore wait/signal addresses, CP DMA PFP/ME controls/addresses/commands, DMA status/control/read tags, PFP IB/load control, ring/IB offsets, command buffer bases/sizes, EOP event/data controls, doorbell buffers, PFP completion status, predicate visibility, metadata/indirect/index/GDS backup addresses, sample status, and the beginning of `CP_ME_COHER_CNTL`.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and call-site driven:

- Driver code selects a register field macro pair, shifts a field value by `*_SHIFT`, masks it with `*_MASK`, and ORs it into a 32-bit register value.
- Read paths use `*_MASK` and `*_SHIFT` to decode status fields such as busy bits, queue state, overflow counters, throttle level, context-save busy bits, pipeline counters, sample activity, and DMA state.
- Address programming is split into low and high fields. Many low address registers mask off alignment bits with `0xFFFFFFFC` or `0xFFFFFFF8`; high address fields are usually `0x0000FFFF`.
- Repeated low/high counter pairs define 64-bit values using two full-width 32-bit fields, for example VGT/PA/SC/GE/MS primitive and invocation counters.
- Repeated CU resource and CAC weight definitions form indexed tables encoded as separate macro names rather than arrays.

## State Represented

The macros describe hardware-visible state rather than C variables. Significant state categories include:

- Command processor debug and diagnostic state: CP debug disables, fetch source, DFY address/data/command/status, HPD queue state, append/fence data, scratch registers, atomic pre-op values, PFP/ME DMA controls, and PFP load/IB state.
- Queue and scheduling state: HPD queue mapping/availability, compute wavefront context-save busy bits across pipes and queues, SPI per-CU resource reservations, and resource reservation enable/type/queue masks.
- Cache and memory translation state: TCP status/control/credits, UTCL1 request/invalidation/fault controls, GCR target/command/status, CP DMA source/destination/cache/VMID/TMZ fields, semaphore addresses, metadata and indirect draw/dispatch addresses.
- Power and throttling state: DIDT EDC, GC EDC, PCC, PWRBRK, throttle control/status, stall patterns, hysteresis, rolling power delta, overflow counters, clock monitor, and performance counters.
- Performance/accounting state: CAC aggregate counters, CAC weight tables, pipeline statistics addresses, VGT/PA/SC/GE primitive and invocation counters, EDC/PCC/PWRBRK performance counters, and sample activity bits.

## Dependencies

This header segment depends on consumers knowing the corresponding register addresses and access rules, typically from nearby generated AMD register offset headers for the same ASIC family. The macros themselves do not include type safety, register access helpers, endianness conversion, or read/write sequencing.

Likely dependency patterns:

- AMDGPU register access code will include this header with generated offset headers such as GC 11.0.3 register address definitions.
- Register construction helpers depend on the invariant that every `*_SHIFT` matches its paired `*_MASK`.
- The repeated CP/PFP/ME naming assumes hardware engine distinctions understood by CP packet handling and ring management code.
- The CAC/EDC/DIDT/PWRBRK/PCC fields depend on firmware/SMU or power-management code knowing legal values and ordering constraints.

## Risks and Gotchas

- Boundary truncation: `SQ_SHADER_TMA_HI__ADDR_HI_MASK` has no visible paired shift/register comment in this chunk, and `CP_ME_COHER_CNTL` has only shifts visible here. Consumers need adjacent chunks for complete analysis.
- Generated macro API has no validation. Incorrect field values can silently spill unless callers mask values before shifting or use helper macros that do so.
- Several fields control debug disables, reset disables, clock gating, throttling, memory ordering, privilege, VMID, TMZ, cache policy, and semaphore/DMA behavior. Misprogramming these fields can cause hangs, data corruption, missed interrupts, incorrect memory visibility, or weakened isolation.
- Reserved fields appear in several registers (`reserved27`, `reserved31`, `RESERVED`, `UNUSED`, `RSVD`). Writing nonzero reserved bits can be hardware-sensitive.
- Spelling quirks are part of the ABI-like macro surface, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE_*` and `SRC_VOLATLE`/`DST_VOLATLE`. Callers must use the generated names exactly.
- Many tables are manually expanded by macro name rather than represented structurally. This raises maintenance risk for off-by-one CU/queue/signal mapping assumptions in code that generates or references these names.
- Some status/counter registers use full 32-bit masks while high halves use only 16-bit address fields in address registers. Treating all `_HI` registers as full-width would be incorrect.

## Unresolved Cross-Chunk References

- Previous chunk: the complete `SQ_SHADER_TMA_HI` definition that owns line 27061.
- Previous or earlier chunks: companion register offset/address definitions for all registers named here.
- Next chunk: remaining `CP_ME_COHER_CNTL` mask definitions and any subsequent CP coherency controls.
- Cross-file: call sites that use these macros to program CP DMA, EOP events, GCR/UTCL1 invalidations, CAC/EDC throttling, and SPI resource reservation are needed to determine legal values, sequencing, and reset defaults.


### chunk_9a9f21e90250_0013 lines 29651-32360

# Chunk Research: chunk_9a9f21e90250_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 29651-32360

## Scope

This chunk is a generated-style AMD GC 11.0.3 register field shift/mask header slice. It contains only C preprocessor constants and register/address-block comments. There are no functions, structs, enums, variables, conditionals, loops, inline helpers, or direct MMIO operations in this requested range.

The chunk starts inside the `CP_ME_COHER_CNTL` register definition, with visible mask definitions but not the earlier `__SHIFT` definitions for the same fields. It then covers command processor coherency, graphics/RLC/GE/VGT/PA/SQ/SQC/GDS/SPI field groups, the complete visible `gc_cprs64dec` block for RS64 command processor register maps, then `gc_gl1dec`, `gc_chdec`, and the beginning of `gc_gl2dec`. It ends inside `GL2C_CTRL3`, with only the first visible `__SHIFT` fields for that register.

Visible address-block comments divide the latter part of the chunk into:

- `gc_cprs64dec`, covering MES, MEC, and GFX RS64 command processor register field maps.
- `gc_gl1dec`, covering GL1 arbitration, DRAM burst, GL1C control/status, and UTCL0 retry/status controls.
- `gc_chdec`, covering channel arbitration, burst, credit/delay, CHC/CHCG controls, and status fields.
- `gc_gl2dec`, covering GL2C control/status, address match, writeback invalidate, soft reset, cache metadata/compression controls, and the start of `GL2C_CTRL3`.

## APIs And Data Defined

The exported API is a flat generated macro surface:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Register comments such as `//GDS_ATOM_CNTL` and address-block comments such as `// addressBlock: gc_gl1dec` group the constants but do not compile into C symbols.

Major register families visible in this chunk:

- Command processor coherency and draw setup: `CP_ME_COHER_*`, `GRBM_GFX_INDEX`, `VGT_*`, `GE_*`, and `RLC_GPM_PERF_COUNT_*` macros define coherency base/size/status, per-SE/SA/WGP indexing and broadcast selection, primitive/index/instance controls, transform feedback memory, GE subgroup controls, user VGPR enables/data, stereo, primitive group allocation, and fast GS launch dimensions.
- PA/SQ/SQC and query/state registers: PA line stipple, screen extents, trap-screen counters, SQ thread-trace user data, SQC cache state, TA border-color base addresses, DB occlusion counters, and streamout/primitive counters are represented as packed field masks/shifts.
- GDS and GWS/OA register maps: GDS read/write addresses/data, burst operations, write completion, atomic control/completion/base/size/offset/src/dst/op/read fields, GWS resource controls/counters, ordered append counters/address/incdec/ring size, geometry shader and streamout counter fields.
- SPI shader processor interface controls: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, `SPI_CONFIG_CNTL_2`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL1/2`, and attribute ring base/size fields cover PS/VS/GS/ES/HS/CS configuration, CU/group limits, LDS/GDS enablement, GS throttle counters, and attribute ring sizing.
- `gc_cprs64dec` command processor RS64 maps: MES and MEC RISC-style register fields include program counters, interrupt routine/MTVEC/MIE/MIP/interrupt data, scratch/index/data, CSR-style status/cause/badaddr/cycle/time/instret/ISA/vendor/arch/impl/hart IDs, instruction pointer, data-cache controls, timer compare, doorbell controls, process quantum, general-purpose registers, local aperture/base/mask/instruction/scratch windows, performance counters, pending interrupts, and DC apertures 0-15. GFX RS64 mirrors many of these for two GFX instances with per-instance interrupt, MIP, timer, GP, instruction pointer, pending interrupt, and DC aperture sets.
- `gc_gl1dec` defines GL1 arbitration and status, DRAM burst mask/control, GL1I/GL1R clock-gating override, GL1C control/status, UTCL0 control/status/retry, and GL1C secondary control fields.
- `gc_chdec` defines CH arbitration, burst mask/control, client/channel credit and delay knobs, clock-gating override, VC5 enable, CHC/CHCG control fields, and detailed status bits for FIFO fullness, GL2 request/data stalls, busy flags, pending L2 requests, request tracker state, and VC0/VC1 source/input FIFO state.
- `gc_gl2dec` begins GL2C controls for cache sizing, rates, writeback margins, metadata and latency FIFO sizing, hit queue behavior, MDC settings, read/write coherency, probe/fill behavior, volatile enables, GCR arbitration, status/error bits, address match controls, writeback invalidate completion, soft reset, hash masks, metadata/compression controls, stalls, DCC/recompression options, and the first `GL2C_CTRL3` shifts.

## Control Flow

There is no local control flow. This chunk provides constants consumed by code elsewhere through token-pasted register access macros and generated register tables.

A typical consumer flow is:

1. Include the matching GC 11.0.3 offset/base-index header and this shift/mask header.
2. Name a register field through helper macros or explicit register programming code.
3. Expand the token-pasted `__SHIFT` and `_MASK` definitions from this file.
4. Use the values in read-modify-write helpers, polling paths, interrupt/status decode, or register table initialization.

The order of definitions is generated register-map order, not an executable programming sequence. Any required sequencing for cache flushes, RS64 reset/boot, interrupt acknowledgement, GDS atomic operations, SPI setup, GL1/GL2 cache controls, or channel status polling is external to this header.

## State And Data Effects

The chunk itself has no side effects and stores no runtime state. It is compile-time data.

The represented fields describe mutable hardware state and controls, including:

- Command processor coherency ranges, graphics index broadcast/instance selection, GE/VGT draw parameters, transform feedback buffers, primitive group controls, user VGPR state, and stereo/viewport related controls.
- Query and counter state for DB occlusion, GDS streamout counters, primitive-needed/primitive-written counters, GWS resources, ordered append counters, RLC GPM performance counters, and RS64 performance counters.
- GDS read/write/atomic state, including address, burst count, atomic base/size/offset, source operands, destination, operation selection, completion, and readback fields.
- MES/MEC/GFX RS64 microcontroller state: program counters, interrupt/vector CSRs, scratch registers, general-purpose registers, local and instruction aperture configuration, data-cache aperture configuration, timer compare registers, interrupt data, and pending interrupt state.
- SPI scheduling/configuration state such as wave limits, GS throttling, CU group limits, shader configuration bits, and attribute ring base/size.
- GL1, CH, and GL2 cache/channel controls and observable status: arbitration and burst controls, clock-gating overrides, FIFO fullness/busy flags, GL2 stalls, GL2 cache behavior, address matching, writeback invalidate completion, reset halt, metadata/compression behavior, and DCC error detection fields.

Because this is a mask/shift header, it does not distinguish read-only, write-only, write-one-to-clear, self-clearing, sticky, or reserved-preserve behavior. That behavior must come from the hardware spec or consuming code.

## Dependencies

- Corresponding register offsets and base/index values are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h` and related generated GC headers, outside this chunk.
- Consumers in the AMDGPU GC/GFX stack depend on these exact macro names and numeric values when programming GC 11.0.3 hardware registers through MMIO helpers.
- The macros are tied to generated register naming. Token-pasted users require the register prefix, field spelling, `__SHIFT`, and `_MASK` suffixes to remain exact.
- Many visible register groups are mirrored or repeated by instance: MES versus MEC RS64, GFX RS64 instance 0/1, DC aperture 0-15, GDS streamout counter sets 0-3, and GL/CH FIFO/status families. Consumers depend on those repetitions mapping to separate hardware instances or windows rather than being deduplicated.
- Legal field encodings, reset values, access permissions, reserved-bit write requirements, and hardware sequencing are not encoded here.

## Risks And Invariants

- Numeric fidelity is the central invariant. Incorrect masks or shifts compile cleanly but can write or read the wrong hardware bits.
- Each `_MASK` must align with its matching `__SHIFT` and intended field width. Multi-bit fields such as address high parts, sizes, queue/counter fields, GWS resource fields, process quantum values, priority counters, aperture modes, GCR arbitration controls, FIFO sizes, and status counts are especially sensitive.
- Boundary risk: the chunk begins with `CP_ME_COHER_CNTL` mask definitions whose matching shifts and register marker are before line 29651.
- Boundary risk: the chunk ends after the first six `GL2C_CTRL3` shift definitions; the remaining shifts and masks for `GL2C_CTRL3` continue after line 32360.
- Full-width masks such as `0xFFFFFFFFL` represent 32-bit payloads or readbacks. Narrowing them, changing suffixes, or treating them as signed values could break helper packing on different build targets.
- Handshake/status fields such as `DONE`, `COMPLETE`, `PENDING`, `INTERRUPT`, `ACK`, `STATUS`, `STALL`, `BUSY`, `FULL`, and `RESET` can affect polling and clear paths. Wrong masks can cause lost interrupts, stuck waits, missed cache flush completion, or accidental acknowledgements.
- Aperture/base/mask pairs and low/high register pairs must remain paired by register family and instance. Mixing MES, MEC, and GFX RS64 aperture fields would target different command processor address windows.
- Many fields include reserved or unused regions. This header names them but does not grant permission for arbitrary writes; consumers should preserve reserved bits unless hardware documentation says otherwise.
- Apparent repetition is intentional generated hardware surface. Manual cleanup, sorting, or sharing of definitions across instances would risk breaking token-pasted consumers and instance-specific programming.

## Unresolved Cross-Chunk References

- The start of `CP_ME_COHER_CNTL`, including its register comment and visible `__SHIFT` definitions for the masks at this chunk boundary, is before line 29651.
- The remainder of `GL2C_CTRL3`, including later shift definitions and all matching masks, continues after line 32360.
- Register offsets, base indices, reset values, access type metadata, and reserved-bit semantics are outside this shift/mask chunk.
- Valid enumerated values for fields such as primitive type, index type, GS output primitive type, SPI configuration selections, GDS atomic operation selection, RS64 control modes, cache sizing/rates, fill sizes, arbitration modes, and GL2C compression options are not documented in this header slice.
- Runtime sequencing for coherency operations, GDS atomics, RS64 boot/interrupt/cache control, SPI throttling, GL1/CH/GL2 reset/cache operations, and interrupt/status polling must be resolved from consuming AMDGPU code or hardware specifications.


### chunk_fa3ff903cec5_0014 lines 32361-34948

# Chunk Research: chunk_fa3ff903cec5_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 32361-34948

## Scope

This chunk is part of a generated AMD GC 11.0.3 register bitfield header. It exports preprocessor constants only: each visible register field is represented as a `__SHIFT` macro and a matching `__MASK` macro. There are no functions, structs, inline helpers, branches, or runtime storage in this range.

The chunk starts in the middle of `GL2C_CTRL3`: fields before `IO_CHANNEL_ENABLE` are defined above the chunk. It ends exactly after `GDS_PERFCOUNTER0_SELECT1`; the next register group, `GDS_PERFCOUNTER1_SELECT1`, begins on the following line outside the chunk.

## API Surface

The public API is the set of C preprocessor names consumed by AMDGPU register access code. Callers combine these constants with register addresses from companion `*_d.h` headers and low-level MMIO helpers to build, mask, extract, or update hardware register values.

Visible macro families include:

- GL2 cache/control fields: `GL2C_CTRL3`, `GL2C_LB_CTR_CTRL`, `GL2C_LB_DATA0` through `GL2C_LB_DATA3`, `GL2C_LB_CTR_SEL0`, `GL2C_LB_CTR_SEL1`, `GL2C_CTRL4`, and `GL2C_DISCARD_STALL_CTRL`.
- GL2A arbitration/addressing controls: `GL2A_ADDR_MATCH_CTRL`, `GL2A_ADDR_MATCH_MASK`, `GL2A_ADDR_MATCH_SIZE`, `GL2A_PRIORITY_CTRL`, `GL2A_CTRL`, and `GL2A_RESP_THROTTLE_CTRL`.
- `gc_gl1hdec` fields: GL1H arbitration, credits, burst controls, and busy/status fields.
- `gc_perfddec` data registers: low/high counter result registers for CP, GRBM, GE, PA, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, TCP, GL2, GL1, CH, CB, DB, RLC, RMI, GCR, PA_PH, UTCL1, CHA, and GUS blocks.
- TCP perf filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN`.
- `gc_perfsdec` select/control registers: perf counter selection macros for CP, GRBM, shader engines, GE, PA, SPI, PC, SQ/SQG, GCEA, SX, and GDS.
- SQ thread trace setup/status fields: `SQ_THREAD_TRACE_BUF0_BASE`, `SQ_THREAD_TRACE_BUF0_SIZE`, `SQ_THREAD_TRACE_BUF1_BASE`, `SQ_THREAD_TRACE_BUF1_SIZE`, `SQ_THREAD_TRACE_CTRL`, `SQ_THREAD_TRACE_MASK`, `SQ_THREAD_TRACE_TOKEN_MASK`, `SQ_THREAD_TRACE_WPTR`, `SQ_THREAD_TRACE_STATUS`, `SQ_THREAD_TRACE_STATUS2`, and trace counters.

The common conventions are stable across the chunk:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position.
- `REGISTER__FIELD_MASK` gives the full bit mask for the field.
- Counter result registers typically expose a single 32-bit field such as `PERFCOUNTER_LO`, `PERFCOUNTER_HI`, `DATA`, `COUNT`, or `CNTR`.
- Select registers commonly use packed event selectors and modes: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `SPM_MODE`, `CNTR_MODE`, `PERF_MODE`, `PERF_MODE1`, `PERF_MODE2`, and `PERF_MODE3`.

## Control Flow

There is no executable control flow in this chunk. Hardware control semantics are encoded as bit positions:

- Counter lifecycle registers expose start/load/clear/enable bits, for example `GL2C_LB_CTR_CTRL__START`, `LOAD`, `CLEAR`, and `PERF_CNTR_EN_OVERRIDE`.
- Perf monitor control is represented through `CP_PERFMON_CNTL` fields for perfmon state, SPM state, enable mode, and sample enable.
- Window and latency stats controls expose `INDEX`, `ALWAYS` or `CLEAR`, and `ENABLE` fields for CP/CPF/CPG/CPC counter windows.
- SQ/SQG perf control fields enable shader-stage counting (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`) and disable individual ME/pipe perf paths.
- SQ thread trace control fields configure mode, VMID coverage, GL1 perf collection, interrupts, double buffering, watermarks, stalls, timers, wave-start behavior, sync markers/draws, auto-flush behavior, and draw-event capture.

Runtime sequencing is owned by code outside this header. Typical users must select counters, clear or start collection, sample/read low/high data registers, and interpret status bits using these masks.

## State and Hardware Meaning

This chunk describes mutable GPU register state rather than software state.

Important state categories visible here:

- Cache/coherency and memory behavior: GL2C and GL2A fields control metadata coherency, priority routing, hash behavior, uncached/read-bypass behavior, writeback optimization, GMI disabling, NACK behavior, safe mode, discard stalls, address matching, and response throttling.
- Performance counter data: many `*_PERFCOUNTER*_LO` and `*_HI` registers expose 32-bit halves of sampled counters. Some combined high registers, such as `GCEA_PERFCOUNTER_HI` and `GUS_PERFCOUNTER_HI`, also include compare-value fields.
- Performance counter selection: `*_SELECT` and `*_SELECT1` registers choose event IDs and counter modes for multiple hardware blocks. The repeated layout suggests pairs of selectors per register, with additional selectors in the `SELECT1` companion registers.
- GRBM busy-mask selection: GRBM select registers include per-block busy/clean user-defined mask bits for DB, CB, TA, SX, SPI, SC, PA, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, RMI, and per-shader-engine variants such as UTCL1, GL1CC, GL1H, PC, and SEDC.
- TCP filtering: TCP filter registers can filter by buffer/flat/dimension/data format/numeric format/sw mode/sample count/opcode type/SLC/DLC/GLC/compression and enable each filter independently.
- SQ thread tracing: buffer base/size, write pointer, busy/status, token masks, and dropped/draw/marker counters describe trace-buffer ownership and capture progress.
- GCEA result control: `GCEA_PERFCOUNTER*_CFG`, `GCEA_PERFCOUNTER2_MODE`, and `GCEA_PERFCOUNTER_RSLT_CNTL` expose event ranges, compare modes/values, start/stop triggers, enable-any, clear-all, and stop-on-saturate controls.

## Dependencies

This header depends on preprocessor inclusion by AMDGPU driver code; the chunk itself has no `#include`s. Practical use depends on:

- The matching register-address header for GC 11.0.3, likely the companion `gc_11_0_3_d.h`, which defines register offsets.
- AMDGPU register access helpers and macros that combine shifts/masks with MMIO reads and writes.
- Hardware documentation or generated register database semantics for valid enum values in fields such as `PERF_SEL`, `SPM_MODE`, `CNTR_MODE`, `PERF_MODE`, thread trace modes, and cache-control tuning bits.
- Adjacent chunks of this same oversized header for complete register definitions cut by the chunk boundaries.

## Risks

- Boundary incompleteness: `GL2C_CTRL3` is partial at the start of this chunk. A reader using only this report would miss earlier fields such as metadata coherency, nofill, next-line prefetch, bank-linear hash mode, HTILE priority, and uncached atomic conversion shifts.
- Generated-header drift: masks and shifts must match silicon/register database definitions exactly. Manual edits would be high risk because a one-bit error changes hardware programming behavior.
- Reserved or undocumented bits are not named here. Callers must preserve unknown bits during read-modify-write unless the owning driver path intentionally writes full register values.
- Counter read consistency is external. Low/high counter halves may require specific ordering, latching, or perfmon state control that is not encoded by these macros.
- Repeated select-register layouts are easy to misuse: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, and `PERF_SEL3` occupy different bit ranges across base and `SELECT1` registers.
- Thread trace fields expose buffer addresses, sizes, interrupts, stalls, and write pointers; incorrect programming could cause missing traces, dropped data, or writes to unintended GPU memory.
- Some control bits alter cache priority, coherency, throttling, or disable paths. These are performance- and correctness-sensitive and should be changed only by code that has ASIC-specific validation.

## Unresolved Cross-Chunk References

- Lines before 32361 contain the opening part of `GL2C_CTRL3`; this chunk only includes fields from `IO_CHANNEL_ENABLE` onward plus the masks.
- The previous chunk likely contains `GL2C_CM_CTRL2` and the start of the GL2C control-register sequence, which is needed to describe the whole GL2C block coherently.
- The next chunk continues the GDS perf select sequence with `GDS_PERFCOUNTER1_SELECT1`, `GDS_PERFCOUNTER2_SELECT1`, `GDS_PERFCOUNTER3_SELECT1`, and then subsequent select registers such as TA. The GDS selector family is therefore incomplete in this chunk.
- Register addresses are not present in this `_sh_mask.h` file; the merged file report should connect these field macros to the corresponding address definitions from companion generated headers.
- Valid event selector values for performance counters are not present in this chunk. They may live in hardware docs, PM4/perfmon code, or other AMDGPU perf counter tables.


### chunk_67c78902c00d_0015 lines 34949-37514

# Chunk Research: chunk_67c78902c00d_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 34949-37514

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, storage, includes, or executable statements are defined in this range.

The range starts at `GDS_PERFCOUNTER1_SELECT1` after the preceding `GDS_PERFCOUNTER0_SELECT1` definition and ends at the `RLC_CLK_COUNT_STAT` register comment, before that register's field macros.

Major register groups visible in this chunk:

- Performance counter selector and filter registers for `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, `CHA`, and `GUS`.
- RLC streaming performance monitor registers: ring base/size/pointers, mux select access, accumulator RAM/control/status/mode/threshold/sample count, pause/status, clock counts, RSPM request/return, command/ack, and spare fields.
- Clock and voltage-related blocks under `gc_gdfll_gdfll_dec`, `gc_gdfll_se_gdfll_dec`, `gc_grtavfs_grtavfs_dec`, `gc_grtavfs_se_grtavfs_dec`, and `gc_grtavfsdec`.
- Hypervisor and GPU IOV-facing registers under `gc_hypdec`: VF enable/config/status, SDMA status/busy status, RLCV timers, doorbell status, masks, semaphores, busy/clock controls, scheduler controls, interrupt status/force/clear/disable, ucode access, scratch access, GPM/SRM/PACE/LX6 memory windows, and GTS offsets.
- Pipe steering and user-visible fuse/configuration registers: `GL2_PIPE_STEER_*`, `GL1_PIPE_STEER`, `CH_PIPE_STEER`, `GC_USER_*`, and `CGTS_USER_TCC_DISABLE`.
- Command processor hypervisor registers under `gc_cphypdec`: PFP/ME/MEC ucode address/data/checksum, CP RAM access, instruction-cache base/control/op-control, MES/MEC/RS64 memory base and bounds.
- GRBM hypervisor registers under `gc_grbm_hypdec`: indexed SR select/data, queue control SR data, IH cookie pointer, and SE remapping.
- GC VM shared hypervisor framebuffer size/offset registers for `VF0` through `VF15`.
- RLC core registers under `gc_rlcdec`: control, version, status, timestamps, GPM timers, legacy interrupt status/clear, interrupt status, MGCG control, jump-table restore, delay, GPU clock capture/count, ucode flags, thread reset/cache invalidate, CP DMA completion, and clock count control.

## APIs And Macro Surface

The exposed API is the generated macro naming contract used by AMDGPU register access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the shifted bit mask.

Consumers normally pair these macros with address definitions from sibling GC 11.0.3 register offset headers, then use AMDGPU register helpers or direct MMIO read/modify/write code. This chunk does not provide type safety or helper functions; the macro names themselves are the ABI-like surface.

Common field patterns:

- Perf counter selectors use `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*` fields. Most selector fields use 10-bit event IDs and high-nibble mode fields.
- Filter/control registers expose enable/select masks, including `CB_PERFCOUNTER_FILTER` fields for operation, format, clear, MRT, sample count, and fragment count filtering.
- RLC SPM fields expose ring-buffer programming, mux select addressing/data, accumulator start/reset/rearm strobes, mode bits, status flags, RSPM request/return payloads, and command acknowledgement.
- GRTAVFS/GDFLL fields expose target frequency/voltage, request/valid bits, read/write control/status, PSM count/sample controls, clock mux controls, and EDC hysteresis status.
- GPU IOV/hypervisor fields expose VF enable/count, context size/location/offset, scheduler block, active function ID, VM/SDMA busy/status bitmaps, doorbell status set/clear, interrupt routing, ucode checksums/data windows, semaphores, and scratch/data windows.
- CP hypervisor fields expose ucode RAM address/data windows, instruction/data cache base address components, VMID/cache policy/execute-disable controls, invalidate/prime operations, and memory bounds.
- RLC timer/control fields expose enable, auto-rearm, interrupt-clear, status, enable-sync, and auto-rearm-sync bits.

## Control Flow

There is no direct control flow in this header chunk. All sequencing is implied by register semantics and implemented in external driver code.

The visible fields imply several external programming flows:

- Performance monitoring code selects events and modes, optionally applies CB filters, configures RLC SPM ring/mux/accumulator state, starts or rearms sampling, then polls status/ack/done fields and reads ring or data RAM windows.
- RTAVFS/GRTAVFS access code writes an internal register address/data pair, asserts read or write enable, then polls write-ack or read-data-valid status.
- GPU virtualization code enables VFs, configures context regions, checks VM/SDMA busy state, updates doorbell and interrupt masks, and uses scheduler/active-function fields to coordinate VF/PF behavior.
- CP/RLC firmware-loading or validation code writes ucode address/data windows, reads checksums, configures cache base/bounds, invalidates or primes instruction caches, and waits for completion status bits.
- RLC timer code programs timer intervals, enables timers, clears interrupts, and observes timer status/sync bits.
- Pipe steering and user configuration code applies hardware topology, redundancy, disabled unit, shader rate, and framebuffer partition information.

## State Represented

This chunk maps many classes of GPU hardware state:

- Selector state: performance event IDs, counter modes, perf modes, filter selectors, and mux selectors.
- Buffer state: SPM ring base, size, write/read pointers, segment thresholds, segment sizes, and data RAM addresses/data.
- Control strobes: reset/start/rearm/sample, pause, command, request, read/write enable, reset override, timer interrupt clear, cache invalidate/prime, and clock sample/reset/run.
- Status and synchronization: done, busy, overflow, armed, sequence in progress, FIFO empty, FSM state, ack, command done, valid, timer status, enable sync, auto-rearm sync, doorbell status, interrupt pending, and SDMA/VM busy bitmaps.
- Virtualization state: VF enable count, context sizing/offset, active function ID, VF framebuffer size/offset for 16 VFs, VF/PF indexed register selection, semaphores, and IOV interrupt controls.
- Firmware/memory access state: ucode address/data/checksum windows, CP RAM read/write addresses, instruction/data cache base and bound registers, RLC/GPM/SRM/PACE/LX6 memory address/data windows, scratch address/data, and GTS offset registers.
- Hardware topology state: GL2/GL1/CH pipe-to-channel steering, shader array and primitive availability, RB/RMI redundancy, backend/TCC disable masks, SE remapping, and shader rate configuration.
- Clock/power/performance state: GFX/ref clock counters, GPU clock capture/count, RLC busy/clock controls, MGCG control, RTAVFS target frequency/voltage, GDFLL EDC hysteresis, and PSM sampling.

## Dependencies

Correct use of these macros depends on:

- Matching GC 11.0.3 register address definitions, typically in sibling generated offset/header files for the same ASIC block.
- AMDGPU MMIO helper macros and generated register tables that expect this exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme.
- Hardware specification semantics for read-only, write-only, write-one-to-clear, self-clearing, and latched status fields. This header exposes bit layout only, not access policy.
- Adjacent chunks of this same file for incomplete boundary registers and for comparing repeated generated blocks.
- Higher-level AMDGPU subsystems for performance monitoring, RLC firmware/control, CP firmware/cache management, virtualization, GFX topology setup, and AVFS/clock management.

## Risks

- The chunk starts after `GDS_PERFCOUNTER0_SELECT1`; only `GDS_PERFCOUNTER1_SELECT1` through `GDS_PERFCOUNTER3_SELECT1` are visible here. A merged report needs the previous chunk for the complete GDS perfcounter sequence.
- The chunk ends at the `RLC_CLK_COUNT_STAT` comment. Its field macros are outside this range, so the RLC clock-count status definition is incomplete here.
- Many repeated perfcounter selector blocks differ only slightly. For example, some counters have only `PERF_SEL`/`PERF_MODE`, while others include `PERF_SEL1`, `CNTR_MODE`, or `SELECT1` companion fields. Consumers must not assume all instances have identical fields.
- Full-width masks such as `0xFFFFFFFFL` are common for address/data/status payloads. Incorrectly treating all such registers as writable data can corrupt status, command, or memory-window state.
- Several fields are likely strobes or acknowledgements, such as SPM start/rearm/reset bits, RTAVFS read/write enables, cache invalidate/prime, and timer interrupt clear. The header does not say whether these are self-clearing, write-one-to-clear, or level-sensitive.
- `RLC_SPM_ACCUM_CTRL__StrobeStartSpm__SHIFT` is `0x4` while its mask is `0x000000F0L`, covering four bits. That may encode multiple start lanes or a generated field width, but a consumer expecting a single strobe bit would be wrong.
- Some status masks are wider than their singular field names suggest, such as `RLC_SPM_STATUS__SE_RSPM_IO_BUSY_MASK` covering bits 4-11. These likely represent per-instance bitmaps and require external semantic confirmation.
- CP/MES aliases such as `CP_MES_IC_BASE_*` and `CP_MES_MIBASE_*`, or `CP_MES_DC_BASE_*` and `CP_MES_MDBASE_*`, share similar bit layouts. Consumers must choose the correct register address alias for the firmware generation and engine being programmed.
- Virtualization and hypervisor-facing registers can affect PF/VF isolation, doorbells, interrupts, and per-VF framebuffer windows. Bitfield correctness is security-sensitive, but this generated mask header cannot validate policy.

## Unresolved Cross-Chunk References

- Previous chunk: needed for `GDS_PERFCOUNTER0_SELECT1` and any preceding GDS perfcounter selector definitions to understand the full GDS perfmon block.
- Previous broader file context: needed to compare these `*_PERFCOUNTER*` blocks with earlier instances and to identify whether any selector layout differences are intentional hardware variation or generator artifacts.
- Next chunk: needed for all `RLC_CLK_COUNT_STAT` shifts and masks, since this chunk contains only the register comment at line 37514.
- Adjacent RLC chunks: needed to complete the clock-count control/status workflow and any later RLC doorbell or RLCG fields following `RLC_CLK_COUNT_STAT`.
- External consumers: needed to determine access semantics for SPM accumulators, RTAVFS internal-register transactions, CP cache operations, timer interrupt clear bits, VF/doorbell controls, and full-width status/data windows.


### chunk_c6dea08228a5_0016 lines 37515-39992

# Chunk Research: chunk_c6dea08228a5_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 37515-39992

## Scope

This chunk is a generated AMD GPU register bitfield header segment. It contains C preprocessor macros for register field shifts and masks only; there are no functions, structs, enums, includes, or executable statements in this line range.

The range starts inside the `RLC_CLK_COUNT_STAT` register definition: its register comment and first shift definitions are just before line 37515, while this chunk contains the tail shifts and all masks. It then continues through a large part of the `gc_rlcdec` register block, covering RLC doorbells, power gating, thread control, FED error status, clock gating, UTCL1, SPP profiling, residency counters, interrupt-router status, XT interrupt vectors, SMU/IMU command registers, and memory sleep control. At line 39288 it enters `// addressBlock: gc_rlcsdec` and defines RLCS decode status/control registers through the beginning of `RLC_RLCS_GCR_DATA_2`. The final register is incomplete: only the two `PHASE_4`/`PHASE_5` shift definitions for `RLC_RLCS_GCR_DATA_2` are visible before the chunk ends.

## APIs And Constants

The exported API is the macro namespace consumed by AMDGPU register access code. Each field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, the low bit position.
- `<REGISTER>__<FIELD>_MASK`, the already-positioned 32-bit mask.

The first visible definitions complete `RLC_CLK_COUNT_STAT` with status bits for `GFXCLK_VALID`, `REFCLK_VALID`, `REFCLK_RUN_RESYNC`, `REFCLK_RESET_RESYNC`, `REFCLK_SAMPLE_RESYNC`, and upper reserved bits.

The `gc_rlcdec` portion includes these major groups:

- RLCG doorbell programming: `RLC_RLCG_DOORBELL_CNTL`, `RLC_RLCG_DOORBELL_STAT`, eight low/high data registers for doorbells 0-3, and `RLC_RLCG_DOORBELL_RANGE`. The control registers expose four 2-bit doorbell modes, a doorbell ID, an ID enable bit, valid status bits, and full-width payload data fields.
- RLC GPU clock and power management: `RLC_GPU_CLOCK_32_RES_SEL`, `RLC_GPU_CLOCK_32`, `RLC_PG_CNTL`, `RLC_DYN_PG_STATUS`, `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_PG_DELAY_3`, `RLC_WGP_STATUS`, `RLC_PG_ALWAYS_ON_WGP_MASK`, `RLC_MAX_PG_WGP`, and `RLC_AUTO_PG_CTRL`.
- GPM scheduling and general registers: `RLC_GPM_THREAD_PRIORITY`, `RLC_GPM_THREAD_ENABLE`, `RLC_GPM_GENERAL_0` through `_16`, `RLC_GPM_INT_DISABLE_TH0`, `RLC_GPM_INT_FORCE_TH0`, `RLC_GPM_INT_STAT_TH0`, `RLC_GPM_LEGACY_INT_DISABLE`, and `RLC_PACE_INT_STAT`/`RLC_PACE_INT_DISABLE`.
- FED and error-status surfaces: `RLC_RLCS_FED_STATUS_0`, `RLC_RLCS_FED_STATUS_1`, SPM/GPM UTCL1 error registers, `RLC_CP_STAT_INVAL_STAT`, `RLC_CP_STAT_INVAL_CTRL`, `RLC_FIREWALL_VIOLATION`, and `RLC_PACE_TIMER_INT_0/1`.
- Clock-gating controls: `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, and their `_3D` variants.
- SERDES/SRM index and data controls: `RLC_SERDES_RD_INDEX`, `RLC_SERDES_RD_DATA_0` through `_3`, `RLC_SERDES_MASK`, `RLC_SERDES_CTRL`, `RLC_SERDES_DATA`, `RLC_SERDES_BUSY`, `RLC_SRM_CNTL`, `RLC_SRM_GPM_COMMAND_STATUS`, `RLC_SRM_INDEX_CNTL_ADDR_0` through `_7`, `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`, and `RLC_SRM_STAT`.
- UTCL1 controls and status: `RLC_GPM_UTCL1_CNTL_0/1/2`, `RLC_SPM_UTCL1_CNTL`, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, and SPM/GPM thread-specific UTCL1 error registers.
- RLCV, RLCP, and XT doorbell families: each family has a range register, control register, status register, and four low/high data pairs using the same doorbell mode, ID, validity, and full-width data patterns as RLCG.
- SPP and shader profiling controls: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_CAPTURE_EN`, threshold registers, inflight read address/data, profiling info registers, global shader ID/valid, status, private statistics, level max, stall-state update, PBB info, reset, and CAM address/data/ext address/ext data.
- Residency counters: power, clock, deep-sleep, ULV, PCC, and general residency control, event counter, and reference counter registers.
- GFX IH client controls and status: `RLC_GFX_IH_CLIENT_CTRL`, `RLC_GFX_IH_ARBITER_STAT`, and status bitmaps for SE low/high, SDMA, and other clients.
- XT/LX6 microcontroller controls: `RLC_LX6_CNTL`, `RLC_XT_CORE_STATUS`, `RLC_XT_CORE_INTERRUPT`, `RLC_XT_CORE_FAULT_INFO`, reset/reserved registers, `RLC_XT_INT_VEC_FORCE`, `RLC_XT_INT_VEC_CLEAR`, `RLC_XT_INT_VEC_MUX_SEL`, and `RLC_XT_INT_VEC_MUX_INT_SEL`.
- SMU, RLCV, SRM, and IMU command/mailbox registers: `SMU_RLC_RESPONSE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `RLC_SMU_MESSAGE`, `RLC_SMU_MESSAGE_1/2`, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_ABORT`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1` through `_5`, `RLC_IMU_BOOTLOAD_ADDR_HI/LO`, `RLC_IMU_BOOTLOAD_SIZE`, `RLC_IMU_MISC`, and `RLC_IMU_RESET_VECTOR`.
- Miscellaneous monitor/control registers such as `RLC_STATIC_PG_STATUS`, `RLC_SEMAPHORE_0` through `_3`, `RLC_R2I_CNTL_0` through `_3`, `RLC_CAPTURE_GPU_CLOCK_COUNT_1/2`, `RLC_GPU_CLOCK_COUNT_LSB/MSB_1/2`, `RLC_GPU_CLOCK_COUNT_SPM_LSB/MSB`, `RLC_CPAXI_DOORBELL_MON_*`, `RLC_MEM_SLP_CNTL`, `RLC_SMU_CLK_REQ`, `RLC_SPARE`, and `RLC_CAC_MASK_CNTL`.

The `gc_rlcsdec` portion begins at line 39288 and includes:

- RLCS decode sentinels and exception registers: `RLC_RLCS_DEC_START`, `RLC_RLCS_DEC_DUMP_ADDR`, and `RLC_RLCS_EXCEPTION_REG_1` through `_4`.
- Clock and deep-sleep controls: `RLC_RLCS_CGCG_REQUEST`, `RLC_RLCS_CGCG_STATUS`, `RLC_RLCS_SOC_DS_CNTL`, `RLC_RLCS_GFX_DS_CNTL`, and `RLC_RLCS_GFX_DS_ALLOW_MASK_CNTL`.
- GPM/RLCS status: `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, `RLC_RLCS_GPM_STAT_2`, aborted power-down sequence status, DIDT force-stall control, IOV command/context/schedule/VM-busy registers, GRBM soft reset, PG-change status/read, IH semaphores, WGP status/read, CP/SPM interrupt control and info registers, DSM trigger, and bootload status.
- Power-brake and idle/busy controls: `RLC_RLCS_POWER_BRAKE_CNTL`, `RLC_RLCS_POWER_BRAKE_CNTL_TH1`, `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, `RLC_RLCS_GRBM_IDLE_BUSY_INT_CNTL`, and `RLC_RLCS_CMP_IDLE_CNTL`.
- RLCS scratch/general registers: `RLC_RLCS_GENERAL_0` through `_16`, each full-width `DATA`, plus auxiliary address registers `RLC_RLCS_AUXILIARY_REG_1` through `_4`.
- Single-purpose RLCS controls: `RLC_RLCS_SPM_SQTT_MODE`, `RLC_RLCS_CP_DMA_SRCID_OVER`, `RLC_RLCS_IMU_VIDCHG_CNTL`, `RLC_RLCS_EDC_INT_CNTL`, `RLC_RLCS_KMD_LOG_CNTL1/2`, `RLC_RLCS_GPM_LEGACY_INT_STAT`, `RLC_RLCS_GPM_LEGACY_INT_DISABLE`, and `RLC_RLCS_SRM_SRCID_CNTL`.
- Bootload ID status bitmaps: `RLC_RLCS_BOOTLOAD_ID_STATUS1` maps IDs 0-31 to bits 0-31, and `RLC_RLCS_BOOTLOAD_ID_STATUS2` maps IDs 32-63 to bits 0-31.
- GCR data registers: complete `RLC_RLCS_GCR_DATA_0` and `_1`, each packing two 16-bit phase fields, then the start of `RLC_RLCS_GCR_DATA_2`.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants for register access helper macros and direct bit manipulation in other C files.

The only structural flow is the generated register order:

1. Finish the `RLC_CLK_COUNT_STAT` register from the previous chunk.
2. Emit a long sequence of `gc_rlcdec` RLC field definitions, grouped by hardware feature and register family.
3. Repeat consistent register templates for RLCG/RLCV/RLCP/XT doorbells and for sets of full-width general, data, counter, and status registers.
4. Transition into `gc_rlcsdec` at line 39288.
5. Emit RLCS decode, exception, sleep, status, interrupt, bootload, power-brake, and scratch register fields.
6. Stop in the middle of `RLC_RLCS_GCR_DATA_2`.

## State

This header does not allocate or mutate C state. Its effective software state is the set of globally visible macro bindings after preprocessing.

The hardware state represented by the macros is broad RLC/RLCS state, including:

- Doorbell configuration, validity, payload data, and address ranges for RLCG, RLCV, RLCP, and XT clients.
- RLC power-gating state, WGP masks/status, static/dynamic PG controls, deep-sleep controls, memory sleep controls, clock-count capture, clock-gating overrides, and residency counters.
- GPM thread priorities/enables, interrupt mask/force/status registers, semaphores, general scratch registers, SRM indexed command/data windows, and SERDES access windows.
- UTCL1 error and control state, CP invalidation status/control, firewall violations, FED error bitmaps, GRBM idle/busy state, IH client state, and power-brake/CMP idle state.
- SPP shader profiling control, capture, threshold, CAM, inflight readback, status, and statistic state.
- XT/LX6 core status, interrupt vectors, fault info, reset vector, and interrupt mux settings.
- SMU/RLC/IMU mailbox and bootload state, including bootload address/size, complete/wait status, firmware ID-loaded bitmaps, and IMU voltage-change handshake bits.
- RLCS GCR phase data and status that continues beyond this chunk.

## Dependencies

The macros in this chunk depend on adjacent generated AMD register headers for register addresses and base indices. For this ASIC family, `gc_11_0_3_sh_mask.h` is paired with `gc_11_0_3_offset.h`, where matching address macros such as `regRLC_RLCG_DOORBELL_CNTL`, `regRLC_PG_CNTL`, `regRLC_RLCS_BOOTLOAD_ID_STATUS1`, and `regRLC_RLCS_GCR_DATA_2` are defined. The same AMDGPU C translation units include this mask header together with offset/default headers and use SOC15 register access helpers.

Downstream code must provide the semantics that are absent here:

- Whether a register is read-only, write-only, read/write, or write-one-to-clear.
- Which fields require preserving reserved bits across read/modify/write sequences.
- Which RLC/RLCS microcontroller state machine or firmware owns a register at a given time.
- Which GPU IP version, XCC instance, virtualization mode, or harvesting configuration makes a register valid.
- How to pair these `_SHIFT`/`_MASK` constants with `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related AMDGPU helpers.

The file itself also depends on generation from AMD hardware register specifications. It provides constants but no local validation that masks are non-overlapping or semantically safe.

## Risks And Edge Cases

- The chunk starts mid-register. `RLC_CLK_COUNT_STAT` is only fully understandable when combined with the previous lines containing its comment and first shift definitions.
- The chunk ends mid-register. `RLC_RLCS_GCR_DATA_2` has visible shifts for `PHASE_4` and `PHASE_5`, but its masks are defined after line 39992.
- Reserved fields are exposed as ordinary macros. Incorrect full-register writes may set or clear reserved bits unless callers preserve hardware reset values or follow the programming guide.
- Several fields look side-effectful, including `*_INT_CLEAR`, `*_ABORT`, safe-mode requests, soft reset, bootload controls/status, semaphore fields, and command/message mailboxes. The header does not encode write-one-to-clear, polling, ordering, or firmware ownership requirements.
- Repeated doorbell blocks share similar field layouts but have different clients (`RLCG`, `RLCV`, `RLCP`, and `XT`). A consumer that assumes the wrong register address while using the right mask could program the wrong doorbell endpoint.
- Bootload ID bitmaps cover IDs 0-63 across two 32-bit registers. Callers translating an arbitrary firmware ID to `STATUS1`/`STATUS2` must handle the 32-ID boundary carefully.
- Large all-bit masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be treated as 32-bit hardware values. External parsers should avoid signed-width assumptions about the `L` suffix.
- Interrupt status bitmaps for IH clients, SEs, SDMA, GRBM, GPM, SPM, PACE, and legacy events are dense and highly repetitive; generation or copy mistakes are hard to catch by inspection.
- The chunk contains fields for power management, clock gating, firmware bootload, and command mailboxes. These are typically sequencing-sensitive in runtime code, but this generated header cannot express sequencing constraints.

## Unresolved Cross-Chunk References

- The `RLC_CLK_COUNT_STAT` opening comment and earliest shift fields precede line 37515.
- The `RLC_RLCS_GCR_DATA_2` mask definitions, following `RLC_RLCS_GCR_DATA_3`, `RLC_RLCS_GCR_STATUS`, and later RLCS fields continue after line 39992.
- Register address and base-index macros for every field in this chunk are outside this line range, primarily in the paired `gc_11_0_3_offset.h` file.
- Reset/default values are not visible in this `_sh_mask.h` chunk and may live in generated default headers for this or adjacent GC revisions.
- Accessor and sequencing logic using these macros is outside this chunk, notably AMDGPU GFX/RLC/IMU code that includes `gc_11_0_3_sh_mask.h`.
- The meanings of hardware acronyms such as RLC, RLCS, RLCG, RLCV, RLCP, GPM, SRM, SPP, FED, UTCL1, CPAXI, IH, XT, LX6, IMU, SMU, GCR, GRBM, DIDT, IOV, and WGP are not defined in this generated header segment.


### chunk_0057a004c370_0017 lines 39993-42421

# Chunk Research: chunk_0057a004c370_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 39993-42421

## Scope

This chunk is a generated-style slice of the GC 11.0.3 shift/mask header. It contains only C preprocessor constants for hardware register bitfields: no functions, structs, enums, storage objects, conditionals, or executable statements appear in the requested range.

The visible range spans the tail of the `RLC_RLCS` register block, complete subranges for `gc_pfvfdec_rlc`, `gc_pwrdec`, and `gc_pspdec`, and the start of the `gc_gfx_imu_gfx_imudec` block. It defines 2,172 macros: 1,085 `__SHIFT` constants and 1,087 `_MASK` constants. The two-count difference is a boundary effect because the chunk begins with `_MASK` definitions for `RLC_RLCS_GCR_DATA_2`, whose matching `__SHIFT` definitions are in the preceding chunk.

## APIs And Data Defined

The exported API surface is the token-pasting macro convention used by AMDGPU register helpers:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for a field.
- `REGISTER__FIELD_MASK` gives the 32-bit field mask, usually with an `L` suffix.
- Consumers combine these with matching offset macros from `gc_11_0_3_offset.h`, commonly through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

Major visible register families:

- `RLC_RLCS` control/status and messaging fields: GCR data/status, perfmon clock state, UTCL2 override behavior, IMU-to-RLC and RLC-to-IMU message data/control/toggle registers, telemetry, mutex, status, IMU RAM access, doorbell fence, SDMA interrupt state, PMM CGCG state, graphics memory power-control data, graphics RM validity, and RLC interrupt handler control/status.
- `gc_pfvfdec_rlc` fields: `RLC_SAFE_MODE`, SPM sample and MC controls, SPM interrupt controls/status/info, CSIB address/length, CP scheduler and EOF interrupt fields, and several spare interrupt registers.
- `gc_pwrdec` clock/power fields: TCC disable, SPI debug clock control, many `CGTT_*_CLK_CTRL` blocks for VGT/IA/WD/GS_NGG/PA/SC/SQ/CP/CPF/CPC/RLC/PH and related blocks, SQ ALU/TEX/LDS clocks, TA/DB/CB clock gating, GL1/GL2/GCEA/GL1C/CHA/GUS/CHC/CHCG internal clock-gating controls, and MGCG override fields.
- `gc_pspdec` fields: MES/MEC/GFX RS64 debug-memory index address/data registers, CPG/CPC PSP debug override bits, GRBM IOV error FIFO metadata, GRBM secure/CAM index/data registers, and the RLC firmware violation address.
- `gc_gfx_imu_gfx_imudec` fields: `GFX_IMU_C2PMSG_0` through `_47`, message flags, C2PMSG access control, power-management IRQ request, MP1/RLC mutexes, IMU/RLC message data and command registers, RLC/IMU status, SOC indirect access request/data/address, VF control, telemetry, scratch registers, timestamp/offset registers, IMU interrupt controller mask/level/edge/priority/status fields, interrupt handler controls, fuse strap, VID change control, clock/bypass/doorbell controls, RLC reset/override/throttle controls, DPM counters, and the start of RLC RAM addressing.

The chunk contains several full-width data fields, including message, scratch, RAM data, command, and context-id registers. It also contains repeated 32-bit one-bit field layouts for IMU interrupt mask, level, edge, and status registers, plus packed 8-bit priority fields in `GFX_IMU_PIC_INT_PRI_0` through `_7`.

## Control Flow

There is no local runtime control flow. The file contributes compile-time constants consumed by C code that performs MMIO reads, writes, and read-modify-write operations.

Typical consuming flow:

1. A GC 11.0.3 source file includes both `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Code names a register and field through a helper such as `REG_SET_FIELD(value, REGISTER, FIELD, new_value)`.
3. The helper token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header to isolate, insert, or extract the bitfield.
4. The resulting value is written to the register offset supplied by the matching offset header and SOC15 base table.

This chunk can therefore affect control decisions indirectly. Status fields such as `GCR_BUSY`, SDMA interrupt pending bits, RLC/IMU message toggles, IMU FIFO overflow/underflow, SOC request error, interrupt status bits, IH busy, and DPM busy masks may be used by polling loops or error handling outside the header.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware state layout for consumers.

Hardware state indirectly affected by consumers includes RLC safe mode, SPM sampling and interrupts, RLC/IMU mailbox traffic, IMU RAM programming, SDMA interrupt acknowledgement, clock gating and power-gating overrides across major graphics blocks, PSP debug access behavior, GRBM virtualization/security CAM state, IMU C2P mailbox permissions, IMU telemetry and scratch state, interrupt-controller routing/masking/priority, GFX clock bypass/divider controls, doorbell fence behavior, RLC reset vector selection, and DPM accumulation counters.

One local consumer anchor is `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, which includes this header and writes `regGFX_IMU_RLC_RAM_ADDR_HIGH`, `regGFX_IMU_RLC_RAM_ADDR_LOW`, and `regGFX_IMU_RLC_RAM_DATA` while programming IMU RLC RAM golden values. This chunk contains the high-address field definition and the next chunk continues the low-address/data fields.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`; it provides `reg...` offsets for the field layouts defined here.
- Local GC 11.0.3 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` supply the token-pasting and MMIO access behavior. This header only supplies field positions and masks.
- SOC15 register base data in `adev->reg_offset[...]` and related GC IP base tables supplies absolute register base addresses.
- Firmware and hardware contracts are external dependencies. IMU, RLC, PSP, MES/MEC, SDMA, GRBM, clock-gating, and interrupt-controller behavior cannot be fully derived from this generated header alone.

## Risks And Invariants

- Exact macro names are API. A rename, missing underscore, changed suffix, or changed field name can break token-pasting consumers even if the numeric value is still correct.
- Shift and mask values must remain synchronized. A correct mask with an incorrect shift will silently encode or decode the wrong field.
- Reserved/TBD fields are still part of the generated layout. Consumers should not infer safe write values from names such as `RESERVED`, `TBD*`, or `BUSY_MASK`; hardware documentation or existing driver sequencing is still required.
- Many fields are control overrides for clock gating, power gating, safe mode, RLC reset, PSP debug behavior, and doorbell fencing. Incorrect masks can cause hangs, lost interrupts, bad power-state transitions, or writes to security/virtualization controls.
- Repeated IMU interrupt definitions are regular but easy to corrupt mechanically: 32 one-bit mask/level/edge/status fields, eight priority registers with four 8-bit fields each, and compact IH routing fields.
- Some field names intentionally repeat concepts with different prefixes, such as `RLC_RLCS_IMU_RLC_STATUS`, `RLC_RLCS_RLC_IMU_STATUS`, `GFX_IMU_RLC_MSG_STATUS`, and `GFX_IMU_RLC_STATUS`. They are not interchangeable.
- Boundary-local completeness checks must account for adjacent chunks. This chunk starts with masks whose shifts are before line 39993 and ends in the middle of a broader RLC RAM register sequence.

## Unresolved Cross-Chunk References

- Lines before 39993 contain the beginning of the `RLC_RLCS_GCR_DATA_*` sequence, including `RLC_RLCS_GCR_DATA_2__PHASE_4__SHIFT` and `RLC_RLCS_GCR_DATA_2__PHASE_5__SHIFT`.
- Lines after 42421 continue the GFX IMU RLC RAM group with `GFX_IMU_RLC_RAM_ADDR_LOW`, `GFX_IMU_RLC_RAM_DATA`, fence controls, fence logs, and later GC 11.0.3 field definitions.
- The file-level include guard, license header, earlier GC register families, later GC register families, and final `#endif` are outside this range.
- The matching `gc_11_0_3_offset.h` must be consulted to map these field layouts to register offsets; this chunk alone cannot identify addresses.
- Actual register sequencing, polling timeouts, lock ordering, firmware protocols, and write restrictions live in AMDGPU implementation files and hardware documentation, not in this macro-only slice.


### chunk_f33de5821647_0018 lines 42422-44690

# Chunk Research: chunk_f33de5821647_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 42422-44690

## Scope

This chunk is the final slice of the GC 11.0.3 shader-mask header. It contains C preprocessor constants only: 1,846 `#define` entries arranged as 923 `__SHIFT`/`_MASK` field pairs, plus address-block comments and the closing `#endif`. There are no functions, structs, enums, or executable statements in this chunk.

The macros form a register-field API for AMD GC hardware access code. Callers combine these constants with register values from companion offset/header files to extract or set bitfields by masking and shifting.

## APIs And Register Groups

The visible API surface is a set of globally named macros following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major groups in this range:

- `GFX_IMU_*`: graphics IMU/RLC RAM, fence, core, reset, isolation, timer, fuse, D-RAM/I-RAM, bootloader, and interrupt gasket fields.
- `GC_CAC_*` under `gccacind`: CAC block/signal selector, CAC threshold, and 32-bit accumulator readouts for CP, EA, UTCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, RLC, and ATCL2 sub-blocks.
- LUT/performance fields: `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_*_LUT_*`, `FIXED_PATTERN_PERF_COUNTER_*`, and `HW_LUT_UPDATE_STATUS`.
- `SE_CAC_*` under `secacind`: shader-engine CAC selector and threshold fields.
- `RTAVFS_REG0` through `RTAVFS_REG194` under `grtavfsind`: real-time AVFS zones, enable masks, VF frequency/voltage codes, CPO average dividers, FSM timing counters, PI/binary-search controls, CPO start/stop/ripple counters, override controls, state/status, and readback fields.
- `SQ_*` under `sqind`: SQ debug status/control and wave state registers, including wave mode, status, trap status, allocation, instruction-buffer counters, PC, scratch, hardware identity, POPS packer, scheduling mode, TTMP registers, M0, and EXEC masks.

Several fields are full 32-bit pass-through masks (`0xFFFFFFFFL`) for RAM data, accumulator values, TTMP values, EXEC halves, and generic data/readback registers. Others pack multiple narrow fields into one 32-bit register, often with repeated patterns across numbered registers.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution. The closing `#endif` at the end of the range terminates the include guard opened earlier in the file, so this chunk is also responsible for closing the header's preprocessing scope.

Hardware-visible control semantics are implied by field names rather than implemented here:

- IMU controls expose reset, stall, debug, power-ok, isolation, VDCI reset, timer start/clear/count/interrupt, fence, bootloader address, and RAM access bits.
- CAC and LUT fields expose counters and update status used by performance/power-management flows.
- RTAVFS fields expose AVFS state-machine configuration, stop points, override selectors, voltage/frequency code paths, CPO counters, and status/error fields.
- SQ fields expose debug busy state, wave residency, wave execution/trap state, allocation state, program counter, scratch, and queue/hardware identity.

Any sequencing rules for using these fields live in driver code or hardware documentation outside this chunk.

## State

The chunk declares no C storage. Its state model is the external GPU register state represented by the bit definitions:

- `GFX_IMU_CORE_STATUS`, `GFX_IMU_GFX_IH_GASKET_CTRL`, `HW_LUT_UPDATE_STATUS`, `RTAVFS_REG121`, `RTAVFS_REG189`, `RTAVFS_REG193`, `RTAVFS_REG194`, and `SQ_DEBUG_STS_LOCAL` are status/readback-oriented groups.
- `GFX_IMU_CORE_CTRL`, reset/isolation registers, timer controls, `GC_CAC_CNTL`, `SE_CAC_CNTL`, LUT tables, and many `RTAVFS_REG*` controls are configuration/control-oriented groups.
- `SQ_WAVE_*` macros describe per-wave architectural/debug state, including trap status, execution masks, temporary trap registers, M0, PC, LDS/VGPR allocation, counters, and hardware identifiers.

Because these macros do not encode access type, reset value, side effects, or locking requirements, users must rely on companion register definitions and higher-level driver logic for safe reads/writes.

## Dependencies

Direct dependencies are minimal: this header fragment depends only on the C preprocessor and the include guard context defined earlier in `gc_11_0_3_sh_mask.h`.

Practical dependencies are external:

- Companion GC 11.0.3 register offset headers map register names to MMIO/indirect addresses.
- AMDGPU register access helpers are expected to use these masks with read/modify/write operations.
- The address-block comments (`gc_gfx_imu_gfx_imu_pspdec`, `gccacind`, `secacind`, `grtavfsind`, `sqind`) imply indirect addressing domains whose selector/index setup is handled elsewhere.
- Hardware documentation or generated source metadata is needed to know allowed values for multi-bit fields, write permissions, and side effects.

## Risks

- Header is generated-style and very large; manual edits risk introducing mismatched shift/mask pairs that compile cleanly but corrupt register programming.
- Many masks are full-width or reserved-field masks. Blind writes using these constants can accidentally alter reserved or write-sensitive bits if callers do not preserve existing register values.
- Several field names imply debug, reset, isolation, bootloader, AVFS, and trap controls. Misuse can hang GPU blocks, perturb power-management state, or break wave debugging.
- Numbered series are easy to index incorrectly. Examples include RTAVFS CPO counters, LUT pattern slots, CAC accumulators, timer instances, and SQ TTMP registers.
- The chunk does not state whether registers are MMIO, indirect, read-only, write-only, write-one-to-clear, or latched; that ambiguity must be resolved by surrounding register access code.
- `RTAVFS_REG188` is not present in the visible numbered sequence, and `GFX_IMU_TIMER*_CMP2` is absent while `CMP0`, `CMP1`, and `CMP3` are present. These may be intentional hardware holes, but cross-checking against the generated source is needed before assuming contiguous tables.

## Unresolved Cross-Chunk References

- The chunk starts at `GFX_IMU_RLC_RAM_ADDR_LOW`; `GFX_IMU_RLC_RAM_ADDR_HIGH` and earlier related RLC RAM/index definitions are immediately before this range and are needed for the complete RAM-address access story.
- The include guard opening, file-level provenance, licensing, and any generated-header warnings are outside this range.
- Register address definitions are not in this chunk, so these masks cannot be tied to concrete offsets here.
- Allowed enum values for fields such as RTAVFS zones, voltage codes, CPO dividers, SQ trap exception bits, scheduler dependency mode, and LUT pattern encodings are not visible here.
- The closing `#endif` confirms this is the final chunk of the file; downstream merged research should connect this tail section to the earlier chunks that define preceding GC, GFX, and SQ register masks.

