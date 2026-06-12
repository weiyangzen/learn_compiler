# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da20f458af53_0001: lines 1-2532
- chunk_cfa0aff0ea68_0002: lines 2533-4998
- chunk_4ab5274126f3_0003: lines 4999-7590
- chunk_8ff3b049b923_0004: lines 7591-10039
- chunk_6abaa286ae51_0005: lines 10040-12497
- chunk_1365b81ed988_0006: lines 12498-15126
- chunk_c31a7180d826_0007: lines 15127-17748
- chunk_0946d6fdcf3a_0008: lines 17749-20304
- chunk_a991c4441220_0009: lines 20305-22811
- chunk_8f11497cfd26_0010: lines 22812-25190
- chunk_92c7d99cc7bd_0011: lines 25191-27647
- chunk_1ac36f500fa4_0012: lines 27648-30195
- chunk_ed7e6c7465d6_0013: lines 30196-32581
- chunk_475f7b5db209_0014: lines 32582-34997
- chunk_0f96c07dde02_0015: lines 34998-37642
- chunk_b9ae210e74fc_0016: lines 37643-40032
- chunk_b3383735c729_0017: lines 40033-42388
- chunk_bdbd6a06a61a_0018: lines 42389-44638

## Synthesized Findings

### chunk_da20f458af53_0001 lines 1-2532

# Chunk Research: chunk_da20f458af53_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 1-2532

## Scope and Role

This chunk is the opening slice of AMD's generated GC 12.1.0 register shift/mask header. It contains the license, include guard, and 2,103 `#define` constants for the `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec` address block. The visible register definitions are almost entirely for `SDMA0_SDMA_*`: SDMA decode/start state, global engine control/status, UTCL1/TLB/cache/invalidation/error state, RAS/poison/memhub controls, and repeated queue register fields.

The chunk covers all field shift/mask pairs for SDMA queues 0 through 5, then begins queue 6. It ends inside `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL`: the shift constants for `GLOBAL_ID`, `PROCESS_ID`, `LOCAL_ID`, and `CONTEXT_QUANTUM` are visible, but the matching mask constants start at line 2533 and are outside this requested range.

## APIs and Macro Surface

- Header API: `_gc_12_1_0_SH_MASK_HEADER` include guard protects a generated C preprocessor namespace of register field constants.
- Naming convention: each field is exposed as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These constants are designed for AMD register helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`, and for direct bit composition with shifts and masks.
- Common SDMA engine macros cover:
  - microcontroller/decode state: `SDMA0_SDMA_DEC_START`, `SDMA0_SDMA_MCU_MISC_CNTL`, `SDMA0_SDMA_UCODE_REV`, and global timestamp registers;
  - engine controls: `SDMA0_SDMA_POWER_CNTL`, `SDMA0_SDMA_CNTL`, `SDMA0_SDMA_CNTL1`, freeze/watchdog/process/global quantum, cache/DCC/HBM page, atomic control, and clock gating controls;
  - engine status: `SDMA0_SDMA_STATUS_REG`, `STATUS1_REG` through `STATUS8_REG`, queue status bitmaps, interrupt status, AQL status, invalid address source/logs, GPU IOV violation logs, RAS status, poison info, and scratch/timestamp registers;
  - UTCL1 and translation state: warmup, page, timeout, watermarks, read/write status, invalidation registers, and read/write XNACK state.
- Queue macros for queues 0-5 are complete and repeated with identical shape:
  - ring-buffer setup: `QUEUE<n>_RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, and `RB_RPTR_ADDR_HI`;
  - indirect-buffer setup: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`;
  - doorbell and context-save setup: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `CSA_ADDR_HI`;
  - scheduling and queue mode: `SCHEDULE_CNTL`, `PREEMPT`, `RB_WPTR_POLL_ADDR_LO/HI`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MQD_BASE_ADDR_LO/HI`, and `MQD_CONTROL`;
  - diagnostics and accounting: `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `UTILIZATION_LO/HI`, `WAIT_UNSATISFIED_THD`, `CONTEXT_STATUS`, and dummy registers.
- Queue 6 is partially visible through `RB_CNTL`, base/pointer registers, IB registers, doorbell registers, CSA address registers, and the shift half of `SCHEDULE_CNTL`.

## Control Flow

This header has no executable control flow, functions, conditionals, or data structures beyond preprocessor definitions. Runtime control flow is created in consuming driver code that reads/writes GC registers and uses these constants to pack or unpack fields.

The implied usage flow in consumers is:

1. Include this header together with `gc_12_1_0_offset.h`, which supplies the corresponding `regSDMA0_*` register offsets.
2. Read a register with AMDGPU MMIO helpers such as `RREG32_SOC15_IP`.
3. Modify fields with `REG_SET_FIELD` or direct `value << REGISTER__FIELD__SHIFT` composition.
4. Write the result back with `WREG32_SOC15_IP`, or decode status with `REG_GET_FIELD` and `*_MASK` constants.

Visible external examples include `sdma_v7_1.c`, which uses `SDMA0_SDMA_QUEUE0_RB_CNTL` fields to enable/disable rings, size ring buffers, configure pointer writeback and doorbells, and check `SDMA0_SDMA_STATUS_REG__IDLE_MASK` / `UCODE_INIT_DONE`. KFD MQD code uses queue 0 SDMA field shifts to initialize SDMA MQDs and doorbell offsets.

## State and Invariants

- The file encodes hardware register layout, not software-owned state. Correctness depends on every `SHIFT` and `MASK` matching the GC 12.1.0 hardware specification and the paired register offsets in `gc_12_1_0_offset.h`.
- Most address fields are aligned by construction: many low address macros start at shift `0x2` and mask with `0xFFFFFFFC` or `0x0FFFFFFC`, reflecting 4-byte-aligned pointer/register encodings. `RB_BASE` stores lower base bits differently from pointer-address fields; consumers must follow each field's own shift/mask instead of assuming one address convention.
- Queue register groups are intended to be layout-identical across queue numbers. Consumers often compute offsets from queue 0 using offset strides while reusing queue 0 field names, so queue 0 field definitions are especially important even when programming queues beyond 0.
- Full-width data/status registers use `0xFFFFFFFFL` masks and shift zero. Multi-bit fields such as `RB_SIZE`, `RB_VMID`, `CMD_VMID`, `CONTEXT_QUANTUM`, and exception/status aggregates require masking to avoid corrupting neighboring fields.
- Reserved fields are represented as ordinary mask/shift macros in several registers. They document occupied bit ranges but should generally not be set by new code unless hardware documentation requires it.

## Dependencies

- Direct companion dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` provides the register addresses and base indexes for the same `SDMA0_SDMA_*` names.
- Primary include users in this tree include `amdgpu/sdma_v7_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and `amdkfd/kfd_device_queue_manager_v12_1.c`.
- The macros depend on AMDGPU register helper conventions from the broader driver: `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32*`, `WREG32*`, `SOC15_REG_ENTRY*`, and SDMA register-offset helper code.
- KFD SDMA MQD initialization depends on these queue field definitions matching `struct v12_sdma_mqd` layout and firmware/hardware expectations for RB, IB, doorbell, AQL, preemption, and MQD base fields.
- This chunk is one slice of a much larger generated header. Later lines define additional queue 6 fields, remaining queues, and other GC register block masks used by the same include users.

## Risks and Fragile Points

- A bad shift or mask silently programs the wrong hardware bits. For SDMA queue fields, that can corrupt ring base/pointer state, enable/disable the wrong queue behavior, break pointer writeback, misroute doorbells, or create VMID/privilege mistakes.
- Address fields are particularly sensitive. Several fields drop low alignment bits through shift `0x2`, while others are full-width or only 24 bits high. Treating all SDMA addresses as the same encoding can truncate or misalign GPU addresses.
- Queue 0 definitions have broader blast radius than their names suggest. Driver code commonly uses queue 0 register fields while programming queue instances by offset arithmetic, so a queue 0 field bug can affect all SDMA queue programming.
- Status and exception masks are used by reset, hang detection, interrupt, debug, and RAS paths. Mislabeling bits such as `IDLE`, `UCODE_INIT_DONE`, page/VM exceptions, ECC exceptions, or poison status can cause false readiness, missed faults, or incorrect recovery decisions.
- The generated suffix `L` on masks assumes normal Linux C integer behavior. Full-width masks such as `0xFFFFFFFFL` must be handled carefully in expressions where signedness or width could matter, especially outside normal kernel `u32` usage.
- This chunk is incomplete at its end. Any analysis or code generation based only on lines 1-2532 would see queue 6 `SCHEDULE_CNTL` shifts without their masks and would miss the rest of the queue 6 register group.

## Unresolved Cross-Chunk References

- Line 2533 continues `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` with the missing mask constants. The following lines also define queue 6 `IB_SUB_REMAIN`, `PREEMPT`, dummy, write-pointer-poll, AQL, minor pointer update, context switch, mid-command, utilization, MQD, and context status fields.
- Later chunks are required to document queues beyond queue 6, any SDMA1 mirrored definitions, and non-SDMA GC register masks in this same `gc_12_1_0_sh_mask.h` file.
- Register offsets, base indexes, and queue spacing are not defined in this chunk; they must be cross-referenced with `gc_12_1_0_offset.h` and consumers such as `amdgpu_amdkfd_gfx_v12_1.c` and `sdma_v7_1.c`.
- Higher-level meanings of field values are not encoded here. For example, legal encodings for `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, cache temporal hints/scopes, AQL packet sizing, response modes, and exception codes require hardware documentation or consuming driver logic.
- The visible include users also rely on non-SDMA field families from later regions of this same generated header, such as `SH_MEM_*`, CP/HQD/MQD fields, MES, GFX, VM hub, and other GC masks; those are outside this requested chunk.


### chunk_cfa0aff0ea68_0002 lines 2533-4998

# Chunk Research: chunk_cfa0aff0ea68_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 2533-4998

## Scope

This chunk is a generated AMD GC 12.1.0 register bitfield header segment. It contains preprocessor constants only: every visible hardware field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, enums, runtime branches, or direct hardware accesses in this range.

The requested range starts inside the `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` definition, continues through the tail of SDMA0 queue 6, full SDMA0 queue 7-9 blocks, SDMA0 virtualization/context/performance/power blocks, then enters the second SDMA instance (`SDMA1_SDMA_*`) and ends inside `SDMA1_SDMA_QUEUE0_RB_CNTL`.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU/AMDKFD register programming code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with register offset macros from paired generated headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, and SOC15 register accessors outside this file.

### SDMA0 Queue Blocks

Lines 2533-2677 complete the visible tail of `SDMA0_SDMA_QUEUE6`:

- `SCHEDULE_CNTL` masks for global/process/local scheduling IDs and context quantum are visible, but the matching shifts begin before this chunk.
- `IB_SUB_REMAIN`, `PREEMPT`, `RB_WPTR_POLL_ADDR_LO/HI`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, utilization counters, wait threshold, MQD base/control, `CONTEXT_STATUS`, and dummy registers are fully visible.
- Queue 6 status fields expose VM/page/timeout/hang/doorbell/ECC/write-pointer exceptions plus selected/idle/expired/exception/context-switch/preempt/write-pointer-update state.

Lines 2678-3403 define full repeated blocks for `SDMA0_SDMA_QUEUE7`, `SDMA0_SDMA_QUEUE8`, and `SDMA0_SDMA_QUEUE9`:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, and `RB_RPTR_ADDR_HI`.
- Indirect-buffer control and addressing: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Doorbell and scheduling fields: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO/HI`, and `SCHEDULE_CNTL`.
- Queue execution and preemption state: `IB_SUB_REMAIN`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, utilization counters, wait threshold, MQD base/control, and `CONTEXT_STATUS`.

The repeated queue shape represents per-queue hardware state for SDMA queue enablement, ring/IB pointers, write-pointer polling, queue VMID/privilege, AQL packet mode, preemption, mid-command save/restore payload, and context-switch diagnostics.

### SDMA0 Virtualization, Context, And Public Register Maps

Lines 3406-3757 cover SDMA0 hypervisor/context metadata:

- `SDMA0_SDMA_VM_CTX_LO/HI`, `ACTIVE_FCN_ID`, `VM_CTX_CNTL`, and `VIRT_RESET_REQ` define VM context address, active VF/PF identity, VMID/privilege/memory type fields, busy status reporting, and virtual reset request bits.
- `SDMA0_SDMA_CONTEXT_REG_TYPE0/1/2` define bitmaps describing which queue context registers belong to context register save/restore groups. The visible type0/type1 maps are queue0-specific and cover queue ring, IB, doorbell, CSA, scheduling, preemption, AQL, mid-command, utilization, MQD, and context status registers.
- `SDMA0_SDMA_PUB_REG_TYPE0/1/2/3` define public register-type bitmaps for SDMA0 global registers: decode start, MCU controls, ucode revision, timestamps, power/control/cache/status registers, UTCL1, freeze, queue status/reset/dequeue, RAS, poison, invalid-address, IOV, interrupt, and clock-gating registers.
- `SDMA0_SDMA_VM_CNTL`, `MCU_CNTL`, `IC_BASE_LO/HI`, `IC_BASE_CNTL`, `IC_OP_CNTL`, and `IC_CNTL` expose VM command, MCU halt/reset/debug, instruction-cache base address/control, cache invalidate/prime, and auto-prime controls.

### SDMA0 PSP, Performance, And Power Blocks

Lines 3760-4024 cover smaller SDMA0 decoder blocks:

- `SDMA0_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET` exposes a full-width data field for the PSP-facing reset-address offset register.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER0_CFG` through `PERFCOUNTER2_CFG` define performance counter select/end/mode/enable/clear fields.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER_RSLT_CNTL` controls selected result counter, start/stop triggers, enable-any, clear-all, and stop-on-saturate behavior.
- `SDMA0_SDMA_PERFCNT_MISC_CNTL` exposes a command opcode field.
- `SDMA0_SDMA_PERFCOUNTER0_SELECT` through `PERFCOUNTER5_SELECT1` define selectable event and counter mode fields for six SDMA performance counters, including SPM mode on the primary select registers.
- `SDMA0_SDMA_PERFCNT_PERFCOUNTER_LO/HI` and `SDMA0_SDMA_PERFCOUNTER0_LO/HI` through `PERFCOUNTER5_LO/HI` expose 32-bit result halves, with the perfcnt high register also carrying a compare value in the upper half.
- `SDMA0_GFX_ICG_SDMA_CTRL` defines clock-gating soft override bits for SDMA sub-blocks and a clock hysteresis field.

### SDMA1 Global Block

Lines 4027-4983 begin the second SDMA instance, `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec:1`, and define SDMA1-wide control/status/state fields:

- Identity, firmware, timestamp, and power/control: `DEC_START`, `MCU_MISC_CNTL`, `UCODE_REV`, global timestamp low/high, `POWER_CNTL`, and `CNTL`.
- `SDMA1_SDMA_CNTL` exposes trap, data/fence swap, mid-command preempt, PIO done ACK, CP/MES synchronization and interrupts, page fault/null/retry timeout interrupts, channel perf counter enable, world switch, context-empty/frozen/IB-preempt/RB-preempt interrupts.
- Tuning and cache fields: `CHICKEN_BITS`, `CACHE_CNTL`, `CNTL1`, `HBM_PAGE_CONFIG`, `PROCESS_QUANTUM0/1`, `WATCHDOG_CNTL`, `ATOMIC_CNTL`, `ATOMIC_PERMS_CNTL`, `ATOMIC_PREOP_LO/HI`, `DCC_CNTL`, `CRD_CNTL`, and `RLC_CGCG_CTRL`.
- Fetch and program state: `RB_RPTR_FETCH`, `RB_RPTR_FETCH_HI`, `IB_OFFSET_FETCH`, and `PROGRAM`.
- Status and scheduling: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `STATUS7_REG`, `STATUS8_REG`, `QUEUE_STATUS0/1`, `GLOBAL_QUANTUM`, `QUEUE_RESET_REQ`, and `QUEUE_DEQUEUE_REQUEST`.
- Translation/cache/fault state: `UTCL1_WARMUPL2_CNTL`, `UTCL1_CNTL`, `UTCL1_WATERMK`, `UTCL1_TIMEOUT`, `UTCL1_PAGE`, `UTCL1_CACHE_CNTL`, `UTCL1_RD_STATUS`, `UTCL1_WR_STATUS`, `UTCL1_INV0/1/2`, `UTCL1_RD_XNACK0/1`, and `UTCL1_WR_XNACK0/1`.
- Error, virtualization, and diagnostics: `EXTERNAL_FROZEN`, `FREEZE_TRIGGER`, `ERROR_LOG`, public dummy registers, `MCU_COUNTER`, `GPU_IOV_VIOLATION_LOG`, `AQL_STATUS`, `TLBI_GCR_CNTL`, `INT_STATUS`, `GPU_IOV_VIOLATION_LOG2`, invalid-address low/high/source, clock-gating status, scratch RAM data/address, timestamp capture control, `CE_CTRL`, `RAS_STATUS`, `POISON_INFO`, and `MEMHUB_CNTL`.

### SDMA1 Queue0 Start

Lines 4984-4998 start `SDMA1_SDMA_QUEUE0_RB_CNTL` and define only the first ring-buffer-control shifts plus the first three masks:

- Visible shifts: `RB_ENABLE`, `RB_SIZE`, `WPTR_POLL_ENABLE`, `RB_SWAP_ENABLE`, `WPTR_POLL_SWAP_ENABLE`, `MCU_WPTR_POLL_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, and `RB_VMID`.
- Visible masks: `RB_ENABLE`, `RB_SIZE`, and `WPTR_POLL_ENABLE`.
- The remaining `RB_CNTL` masks and the rest of queue0 are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only practical flow is compile-time inclusion: once this header is included, the macros become available to C translation units that program or decode the corresponding SDMA registers.

Runtime control flow that depends on these macros is outside this file:

- Queue setup code packs ring, indirect-buffer, doorbell, VMID, and writeback fields before writing SDMA queue registers.
- Scheduler, preemption, and context-switch paths read/write queue status, preempt, AQL, MQD, CSA, and mid-command registers.
- Reset and hang recovery paths read idle/status/watchdog fields and may set queue reset/dequeue/preempt bits.
- Fault, interrupt, RAS, SR-IOV, and GPUVM paths decode UTCL1, XNACK, invalid-address, IOV, poison, RAS, and interrupt-status fields.
- Performance and power-management paths program counter select/config/result controls and clock-gating overrides/status fields.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for fields in memory-mapped hardware registers.

The represented hardware state includes:

- Per-queue SDMA0 queue 6-9 ring-buffer state, including enablement, base addresses, read/write pointers, pointer writeback, pointer polling, privilege, VMID, doorbells, CSA address, MQD address, scheduling IDs, and wait thresholds.
- Per-queue SDMA0 execution state, including IB base/offset/size, IB preemption, AQL packet mode, minor pointer update enablement, context switch status, mid-command control/data save state, utilization counters, and exception bits.
- SDMA0 virtualization state, including VM context address/control, active VF/PF identifiers, virtual reset request bits, and register grouping masks for context/public register save/restore.
- SDMA0 performance and power state, including event selection, counter modes, trigger behavior, saturation behavior, counter values, and clock-gating soft overrides.
- SDMA1 global runtime state, including firmware revision, timestamps, engine control bits, interrupt enables, cache/translation policy, freeze state, scheduling quantum, queue status, watchdog settings, atomics, DCC behavior, and clock-gating status.
- SDMA1 memory translation/fault state, including UTCL1 watermarks, invalidation control, XNACK fault address/vector/VMID fields, invalid address logging, TLBI/GCR credits, IOV violation logs, RAS status, poison information, and memhub speculative read mode.
- SDMA1 queue management state for queues 0-9 at the global status/reset/dequeue level, plus the beginning of queue0 ring-control state.

## Dependencies

- Register address offsets are not defined in this `*_sh_mask.h` chunk. Consumers need the paired GC 12.1.0 offset headers, generated register declarations, or SOC15 register tables to know which MMIO address each field belongs to.
- The macros are intended for AMDGPU/AMDKFD helper APIs that apply masks and shifts consistently, especially `REG_SET_FIELD`/`REG_GET_FIELD` and `RREG32`/`WREG32` style accessors.
- The header depends on generated naming consistency across ASIC-specific register files. Similar SDMA field names appear in other GC/IP-version headers, but field positions are an ASIC ABI and must match the active hardware version.
- The meaning of many fields is only inferable from generated names here. Access type, reset value, sequencing constraints, and legal value ranges are outside this chunk, likely in AMD register specifications or generator inputs.

## Risks And Invariants

- The chunk boundaries split register definitions. The first visible lines are masks for `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` whose shifts are immediately before line 2533, and the final lines are a partial `SDMA1_SDMA_QUEUE0_RB_CNTL`.
- These masks and shifts are hardware ABI constants. A single wrong bit position can corrupt queue setup, cause DMA hangs, lose interrupts, misreport faults, or violate VMID/VF isolation.
- Many queue blocks are highly repetitive. Mechanical deduplication outside the generator would be risky because even small per-queue or per-instance differences may be intentional.
- Address fields encode alignment in their shifts and masks. Several low address fields start at bit 2, instruction-cache base low starts at bit 12, and high address fields can be full-width or narrower in adjacent blocks. Callers must not treat all address fields as raw unshifted 32-bit halves.
- VMID, VFID, VF/PF, privilege, IOV violation, RAS, poison, and invalid-address fields are security and reliability sensitive in GPU virtualization and process isolation paths.
- Doorbell, write-pointer polling, read-pointer writeback, MQD, and CSA fields must stay coherent with queue memory allocation and CPU/GPU-visible buffers.
- UTCL1, XNACK, TLBI/GCR, cache, DCC, and memhub fields affect translation, coherency, and fault handling. Incorrect programming or decoding can hide real page faults or create subtle memory ordering/corruption issues.
- Reserved masks are exposed as macros in several registers. Driver code should preserve reserved bits according to the hardware programming model rather than assuming they are safe scratch bits.
- Numeric masks use an `L` suffix. Normal kernel register helpers should keep operations at the expected register width and avoid signedness surprises.

## Unresolved Cross-Chunk References

- The `SDMA0_SDMA_QUEUE6_SCHEDULE_CNTL` shift macros and earlier queue6 ring/IB/doorbell definitions are before line 2533.
- The remaining `SDMA1_SDMA_QUEUE0_RB_CNTL` masks and the rest of SDMA1 queue0 are after line 4998.
- SDMA0 queue0-5 definitions and SDMA1 queue blocks beyond the queue0 start are outside this requested range.
- Register offset definitions, access permissions, reset values, and generated source database metadata are outside this `*_sh_mask.h` chunk.
- Actual driver programming sequences, required ordering, polling loops, reset flows, and interrupt handlers are in AMDGPU/AMDKFD source files that include this header, not in the header itself.


### chunk_4ab5274126f3_0003 lines 4999-7590

# Chunk Research: chunk_4ab5274126f3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 4999-7590

## Scope

This chunk is a generated-style C preprocessor register field header for AMD GC 12.1.0 SDMA1 registers. It contains only `#define` constants and register-name comments; there are no functions, structs, variables, or executable statements.

The range starts in the middle of `SDMA1_SDMA_QUEUE0_RB_CNTL`: lines 4984-4998, outside this chunk, contain the register comment, the `__SHIFT` definitions, and the first masks. Line 4999 begins with the `RB_SWAP_ENABLE_MASK`. The range ends in the middle of `SDMA1_SDMA_PUB_REG_TYPE1`: line 7590 is the `SDMA_UTCL1_TIMEOUT__SHIFT`, while the remaining shifts and all masks for this register continue at lines 7591-7624.

The complete material visible in this chunk covers:

- The tail of queue 0 ring-buffer control masks, then queue 0 register field masks/shifts from `RB_BASE` through `DUMMY_REG2`.
- Full repeated `SDMA1_SDMA_QUEUE1` through `SDMA1_SDMA_QUEUE9` field definitions.
- The start of the `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec:1` address block at line 7406.
- SDMA1 virtualization/context control fields: `VM_CTX_LO`, `VM_CTX_HI`, `ACTIVE_FCN_ID`, `VM_CTX_CNTL`, and `VIRT_RESET_REQ`.
- Context/public register classification masks: `CONTEXT_REG_TYPE0`, `CONTEXT_REG_TYPE1`, `CONTEXT_REG_TYPE2`, `PUB_REG_TYPE0`, and the first part of `PUB_REG_TYPE1`.

## APIs And Data Model

The public API provided by this chunk is a set of macro constants named as:

- `SDMA1_<register>__<field>__SHIFT`
- `SDMA1_<register>__<field>_MASK`

Consumers combine the shift constants and masks with register reads/writes, commonly alongside matching address macros from `gc_12_1_0_offset.h`. For example, the offset header defines `regSDMA1_SDMA_QUEUE0_RB_CNTL` and `regSDMA1_SDMA_PUB_REG_TYPE1`, while this header defines the bit layout inside those registers.

The per-queue register layout is repeated for queue indices 0 through 9. For each complete queue in this chunk, the register families include:

- Ring-buffer control and addressing: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_LO`, `RB_RPTR_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, and `RB_WPTR_POLL_ADDR_HI`.
- Indirect-buffer controls and pointers: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue notification and scheduling: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `SCHEDULE_CNTL`, and `PREEMPT`.
- Context and MQD-related state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `MQD_BASE_ADDR_LO`, `MQD_BASE_ADDR_HI`, `MQD_CONTROL`, `CONTEXT_SWITCH_STATUS`, and `CONTEXT_STATUS`.
- AQL/mid-command/debug counters: `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `UTILIZATION_LO`, `UTILIZATION_HI`, `WAIT_UNSATISFIED_THD`, `DUMMY_REG`, `DUMMY_REG1`, and `DUMMY_REG2`.

Representative field meanings visible in the queue macros include enable bits, queue size, poll/writeback/swap controls, VMID and privilege fields, address/offset fields, AQL packet sizing, preemption controls, doorbell capture/error bits, context-switch exception bits, utilization counters, MQD base address fields, and context-status bits such as selected/idle/expired/exception/preempt-disable/write-pointer-pending.

The hypdec block adds virtualization and register-classification macros:

- `SDMA1_SDMA_VM_CTX_LO` and `_HI` expose address fields.
- `SDMA1_SDMA_ACTIVE_FCN_ID` exposes `VFID`, `VF`, and reserved bits.
- `SDMA1_SDMA_VM_CTX_CNTL` exposes privilege, VMID, memory physical/type, and busy-status-report enable fields.
- `SDMA1_SDMA_VIRT_RESET_REQ` exposes VF and PF reset request bits.
- `SDMA1_SDMA_CONTEXT_REG_TYPE0/1/2` and `SDMA1_SDMA_PUB_REG_TYPE0/1` define bitmap classifications for context or public SDMA registers.

## Control Flow

There is no control flow in this chunk. The header is consumed by C compilation as textual macro definitions.

Runtime control flow appears only in users that include this header, such as `amdgpu/sdma_v7_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and related GC 12.1.0 AMDGPU/KFD files. Those users decide when to read, write, mask, shift, or compare SDMA registers. This chunk only supplies the numeric bit positions and masks those flows rely on.

## State

No software state is declared or mutated here. The macros describe hardware state fields in SDMA1 registers:

- Queue state: ring-buffer base/read/write pointers, indirect-buffer pointers, MQD base/control, doorbell state, context status, context-switch exceptions, preemption state, and utilization counters.
- Fault/status state: VM holes, page exceptions, command timeout, queue hang, doorbell errors, SRAM/DRAM ECC, and write-pointer/read-pointer ordering exceptions in `CONTEXT_SWITCH_STATUS`.
- Virtualization state: active VF identity, VM context address/control, VF/PF reset request bits, and register-type bitmap metadata.

Because these are constants, the real mutable state lives in GPU registers and firmware-managed queues, not in this header.

## Dependencies

This chunk depends on the generated naming contract shared across AMDGPU register headers:

- `gc_12_1_0_offset.h` supplies register addresses and base-index macros corresponding to these field masks.
- Driver code includes `gc_12_1_0_sh_mask.h` to construct bitfield values for MMIO/register access.
- Existing AMDGPU helper macros outside this chunk typically combine `*_MASK` and `*_SHIFT` values to prepare fields or decode register values.
- The queue macros are part of the larger SDMA1 section; queue 0 begins before this range, and public-register metadata continues after it.

The file itself has no `#include` directives or local type dependencies in this range.

## Risks

The main risk is generated data integrity. A wrong mask or shift compiles cleanly but can cause incorrect SDMA queue programming, broken doorbell handling, invalid VMID/privilege setup, bad pointer writeback, incorrect preemption, or misreported fault/status bits.

The repeated queue layout increases copy/generation risk. Queues 1-9 are structurally identical in this range, so a one-off mismatch in a single queue may be hard to spot by review. Queue 0 is also split by the chunk boundary, so validating its `RB_CNTL` field set requires lines 4984-5006, not this chunk alone.

Address and offset fields frequently use alignment masks such as `0xFFFFFFFCL` with shift `0x2`, while high address registers often use full-width or 24-bit masks. Consumers must not treat all address halves uniformly.

`CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4-6 while the visible shift is `0x4`; consumers need to preserve the multi-bit nature of that field. Similarly, packed bitmap registers such as `CONTEXT_REG_TYPE0/1` and `PUB_REG_TYPE0/1` are classifications of other registers, not queue control registers themselves.

The line range ends before the `SDMA1_SDMA_PUB_REG_TYPE1` masks. Any analysis limited to this chunk cannot fully validate the `PUB_REG_TYPE1` field/mask pairs.

## Unresolved Cross-Chunk References

- `SDMA1_SDMA_QUEUE0_RB_CNTL` begins at line 4984; this chunk only includes masks from `RB_SWAP_ENABLE_MASK` through `RB_VMID_MASK`.
- The preceding SDMA1 public/control/RAS/memhub definitions are outside this chunk and provide immediate context for the queue block.
- `SDMA1_SDMA_PUB_REG_TYPE1` continues at lines 7591-7624 with additional shift definitions and all mask definitions.
- Later `SDMA1_SDMA_PUB_REG_TYPE2` and following public register classification definitions are outside this chunk.
- Matching register address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`.
- Actual read/write behavior is in AMDGPU/KFD consumers such as `sdma_v7_1.c`, `gfx_v12_1.c`, `mes_v12_1.c`, and `kfd_mqd_manager_v12_1.c`, outside this chunk.


### chunk_8ff3b049b923_0004 lines 7591-10039

# Chunk Research: chunk_8ff3b049b923_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 7591-10039

## Scope

This chunk is a middle slice of the generated GC 12.1.0 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,162 `#define` entries. The macro API follows the AMD generated register-header convention: `REGISTER__FIELD__SHIFT` gives the field low-bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these definitions with matching register address macros from `gc_12_1_0_offset.h` and common register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, and `RREG32_SOC15`.

## APIs And Data Defined

The chunk exports compile-time field metadata for SDMA1, GRBM, command processor, primitive assembler, geometry, watchdog/UTCL1, and compute-dispatch registers:

- SDMA1 public, microcontroller, instruction-cache, performance, and clock-gating fields. The range starts inside `SDMA1_SDMA_PUB_REG_TYPE1`, continues through `SDMA1_SDMA_PUB_REG_TYPE2/3`, `SDMA1_SDMA_VM_CNTL`, `SDMA1_SDMA_MCU_CNTL`, SDMA instruction-cache base/control/op fields, `SDMA1_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET`, SDMA performance counter selectors/results for counters 0-5, and `SDMA1_GFX_ICG_SDMA_CTRL`.
- GRBM fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbmdec`: control/read timeout, skew, global and per-SE status, power control, soft reset, clock enable, trap, scratch, read/write/IOV error, invalid pipe, fence, RSMU, UTCL2 invalidation range, SA unit disable, and chicken-bit registers.
- Command processor fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cpdec`: CPC/CPF debug, status, busy and stalled status registers, GRBM free counts, privileged-violation addresses, scratch access, halt hysteresis, generic CP busy/stall/stat registers, ring read/write pointer registers, queue threshold/availability/status registers, command index/data, interrupt debug, debug data, and private violation address fields.
- Primitive assembler and geometry-front-end fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_padec`: VGT FIFO depth/latency registers, IA and WD UTCL1 control/status registers, GE watchdog/status/private-control fields, GFX pipe control, GS wave-id, VGT reset debug, and SA unit disable.
- Compute shader dispatch and state fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_shdec`: `COMPUTE_DISPATCH_INITIATOR`, dispatch dimensions/start/thread counts, pipeline/perfcount enables, program and dispatch packet addresses, scratch bases, `COMPUTE_PGM_RSRC1/2/3`, VMID/resource limits/temp ring, restart coordinates, request control, user accumulators, shader checksum/DDID/interleave, logical XCC and TG chunk controls, CU destination/static thread management across SE0-SE8, `COMPUTE_USER_DATA_0` through `31`, relaunch payload registers, and wave restore address fields.

Several groups are intentionally repetitive by instance number. Examples include SDMA performance counter selectors/results 0-5, GRBM status per SE, compute destination/static thread management per SE, and 32 compute user data registers. These repeated macro names are part of the exported API because generated tables and token-pasting register helpers rely on exact instance suffixes.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly by enabling other driver code to build, mask, set, clear, or decode hardware register fields.

Typical consuming flow:

1. GC 12.1.0 implementation files include `gc_12_1_0_offset.h` for register addresses and `gc_12_1_0_sh_mask.h` for field layouts.
2. Driver code reads or builds a 32-bit register value using these shift and mask constants, commonly through field helper macros.
3. The result is written to MMIO registers, submitted in register programming tables, or decoded while polling/reporting hardware state.

The control-sensitive fields in this chunk describe hardware operations rather than C branches: SDMA freeze/status/cache/perf behavior, GRBM idle/reset/status polling, CP queue and stall state, GE/VGT reset/status control, and compute dispatch/relaunch/resource programming.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable GPU hardware state:

- SDMA1 fields affect copy-engine register grouping, VM command control, microcontroller halt/reset/debug state, instruction-cache base/control/invalidation state, performance counter selection/results, and SDMA clock-gating overrides.
- GRBM fields expose global graphics activity, per-SE busy/clean signals, request-pending bits, soft reset selectors, clock/power controls, trap/watchdog paths, scratch storage, read/write error state, invalid-pipe diagnostics, fence ranges, and virtualization/error reporting.
- CP/CPC/CPF fields expose command processor pipeline status, busy/stalled breakdowns, ring/queue read-write state, debug selection/data, interrupt debug bits, private violation addresses, and queue threshold/availability fields.
- PA/GE/VGT/IA/WD fields expose front-end FIFO depths, UTCL1 fault/status/control bits, watchdog controls, geometry engine private control/status, and reset debug state.
- Compute fields describe dispatch dimensions and launch initiation, shader program resource packing, VMID and resource-limit state, scratch and program addresses, temporary ring sizing, CU targeting, user data payloads, relaunch state payloads, and wave restore addresses.

Many masks are full-register payloads such as address low words, debug data, scratch data, compute dimensions, user data, CU enable masks, and counter values. Other masks are narrow status or control bits packed into shared 32-bit registers.

## Dependencies

- Direct in-tree consumers of this GC 12.1.0 mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`, `sdma_v7_1.c`, `mes_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `soc_v1_0.c`, `imu_v12_1.c`, `gfxhub_v12_1.c`, plus KFD files `kfd_mqd_manager_v12_1.c` and `kfd_device_queue_manager_v12_1.c`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, supplies `reg...` address constants and base-index information. This chunk only supplies field shifts and masks.
- Common AMDGPU/SOC15 register helpers depend on exact macro spellings of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The SDMA definitions are paired with SDMA v7.1 driver code; GRBM/CP status and reset definitions are paired with graphics idle, reset, interrupt, debug, and register-dump paths; compute register definitions are paired with KFD MQD/queue programming and graphics compute setup paths.
- Similar register families appear in other generation headers, but the numeric values here are the GC 12.1.0 hardware contract and should not be inferred from earlier GC versions.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can silently program or decode the wrong hardware field.
- Macro names are an API. Renaming or changing instance suffixes can break token-pasting helpers, generated register tables, or KFD/AMDGPU code even if the numeric value remains correct.
- Repeated register families must stay aligned across instances. SDMA performance counter 0-5, compute user data 0-31, and compute per-SE management registers are especially copy/paste-sensitive.
- Chunk-local validation cannot prove complete register definitions at the boundaries because this range begins and ends inside register groups.
- Reserved fields are defined in several status/control groups. Consumers should preserve reserved bits unless the hardware programming guide explicitly permits writes.
- Full-width masks such as `0xFFFFFFFFL` are valid in this file; tooling should not assume every `_MASK` narrows a bitfield.
- This is generated-style ASIC data. Manual edits risk divergence from the authoritative register database, the matching offset header, and peer GC 12.1.0 generated files.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `SDMA1_SDMA_PUB_REG_TYPE1`, including its heading and earlier shift definitions. This chunk starts at `SDMA1_SDMA_PUB_REG_TYPE1__SDMA_UTCL1_PAGE__SHIFT` and then provides the remaining visible masks for that register.
- Lines after this chunk complete `COMPUTE_RELAUNCH2`, adding `IS_STATE` and all masks, then continue into `COMPUTE_RELAUNCH2_STATE_PAYLOAD`.
- The full header include guard, earlier generated register families, later generated register families, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses and base-index constants are outside this file in `gc_12_1_0_offset.h`; they cannot be derived from this chunk alone.
- The actual driver control paths that consume these fields are outside this chunk. The visible include search identifies GC 12.1.0 AMGPGPU/KFD consumers, but this chunk does not by itself show which fields are actively used for any specific ASIC or firmware path.


### chunk_6abaa286ae51_0005 lines 10040-12497

# Chunk Research: chunk_6abaa286ae51_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 10040-12497

## Scope

This chunk is a slice of a generated AMD GC 12.1.0 register field mask header. It contains only C preprocessor constants: 2,159 `#define` entries under 287 visible register-comment headings. The constants define bit shifts and masks for GPU hardware registers; there are no functions, structs, enums, conditional blocks, or executable statements in this range.

The requested range starts in the tail of `COMPUTE_RELAUNCH2`: the register comment and earlier fields are before line 10040, while this chunk includes `IS_STATE` and the visible masks. The range ends inside `CP_GFX_HQD_IQ_TIMER`: only the first five shift constants are visible through `CLOCK_COUNT`; the remaining fields and all masks continue after line 12497.

## APIs And Data Contract

The API surface is the macro namespace consumed by AMDGPU/KFD register-access helpers. Each register field normally appears as:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Driver code can combine these with helper macros such as `REG_SET_FIELD()` or explicit shifts/masks when composing values for `RREG32_SOC15()`, `WREG32_SOC15()`, MQD setup, golden-register programming, interrupt enable/status handling, and debug/status dumps.

Major visible register groups:

- Compute tail registers at lines 10040-10080: `COMPUTE_RELAUNCH2`, `COMPUTE_RELAUNCH2_STATE_PAYLOAD`, `COMPUTE_DISPATCH_TUNNEL`, `COMPUTE_DISPATCH_END`, `COMPUTE_NOWHERE`, `SH_RESERVED_REG0/1`, and `COMPUTE_PREALLOC_CR_DB_BUFFER_SIZE`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_gccacdec` at lines 10083-10593: GC CAC/LCAC control, aggregate counters, EDC controls, throttle controls, EDC/PCC/PWRBRK/DIDT stall patterns, hysteresis/status/perf counters, CAC soft snapshot, CAC weights for CP/PMM/SDMA/CHC/RLC/GRBM/GLARB, XCD total aggregate counters, weighted-data scaling, and CAC indirect index/data.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gc_ea_cpwd_gceadec` at lines 10598-10939: GC EA CPWD virtual-channel mapping, SDP arbitration/priority/credits/reserves, request control, misc/status registers, backdoor command/data credit registers, invalid opcode reporting, poison/parity error injection and logging, and SDP enable.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gcrdec` at lines 10946-10976: GCR PIO and NHTOE control/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cppdec` from line 10981 onward: CPC interrupt address/info/PASID, CP CU masks, CP virtualization, graphics error bits, CPG/CPC/CPF UTCL1 controls, ring-buffer and queue registers, CP interrupt controls/status, priority/VMID/doorbell ranges, FED status, fatal/F32 interrupts, CP power and ECC state, CP/CPF/CPC debug controls, ME1 pipe interrupt controls/status, context and suspend/resume controls, DDID/HPD controls, and the beginning of graphics HQD configuration.

## Control Flow

There is no local control flow. The only "flow" encoded here is hardware state layout: consumers set, clear, or test named bitfields in 32-bit register values.

Runtime use happens indirectly through files that include this header, including v12.1 AMDGPU/KFD code such as `gfx_v12_1.c`, `mes_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `kfd_mqd_manager_v12_1.c`, and `kfd_device_queue_manager_v12_1.c`. The common usage pattern is:

1. Select a register address from the matching GC 12.1.0 offset header.
2. Read an existing value or start from a default.
3. Use these `__SHIFT`/`_MASK` definitions, often through `REG_SET_FIELD()` or `REG_GET_FIELD()`, to update one field without corrupting adjacent fields.
4. Write the result to hardware, an MQD image, a golden-register table, or inspect it during status/error reporting.

The CP/HQD and doorbell macros near the end of this chunk are especially tied to queue setup and scheduling state. The CAC/EDC/throttle macros in the middle are tied to power/thermal/error-control programming and counters. The EA CPWD macros are tied to credit, virtual-channel, and error-injection/register programming for the graphics external-address path.

## State And Semantics

All visible state is compile-time symbolic metadata for memory-mapped registers. The header does not allocate runtime storage. Correctness depends on each mask matching the documented field width and each shift matching the least-significant bit of that mask.

Several semantic clusters are visible:

- Power/thermal accounting and throttling: `GC_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `EDC_*`, `PCC_*`, `PWRBRK_*`, and `DIDT_*` fields configure counters, thresholds, stall patterns, hysteresis, throttle sources, and performance counters.
- Credit and routing state: `GC_EA_CPWD_*` fields configure VC selection, SDP arbitration, burst limits, tag limits, response credits, reserve pools, request chaining, link-manager behavior, and error handling.
- Command processor queue state: `CP_RB*`, `CP_GFX_HQD_*`, `CP_RB_DOORBELL_CONTROL`, `CP_GFX_MQD_BASE_ADDR*`, and related fields encode ring base addresses, read/write pointers, VMIDs, queue priority, quantum, buffer sizing, doorbells, dequeue requests, mapped/active state, and queue-manager options.
- Interrupt and error state: `CP_INT_*`, `CPC_INT_*`, `CP_ME1_PIPE*_INT_*`, `CP_GFX_ERROR`, `CP_FATAL_ERROR`, `CP_*_F32_INTERRUPT`, `*_FED_STATUS`, UTCL1 controls/errors, and ECC first-occurrence registers encode enable/status bits and error source classification.
- Debug and power gating controls: `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CP_PWR_CNTL`, `CP_CPC_MGCG_SYNC_CNTL`, and related fields expose low-level debug, clock-gating, halt, reset, and override bits.

Some registers are paired lower/upper or low/high values (`*_LO`, `*_HI`, `*_LOWER`, `*_UPPER`). Consumers must preserve the pairing and field widths when constructing 64-bit addresses/counters or split register state.

## Dependencies

Visible and inferred dependencies include:

- The matching GC 12.1.0 register offset/address header, which defines `reg...` names. This file only defines field layout, not register addresses.
- AMD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- AMDGPU/KFD v12.1 components that include this header: graphics initialization, MES, KFD MQD/queue management, SDMA, GFXHUB, IMU, and SOC support.
- Hardware naming and register-generation inputs outside this chunk. The `addressBlock:` comments show this is generated from an ASIC register database, not handwritten API design.
- Neighboring chunks in this same header for complete register definitions that begin before or continue after the requested range.
- Other generated GC versions (`gc_12_0_0_sh_mask.h`, `gc_11_*_sh_mask.h`, etc.) may have similarly named fields with different shifts or masks; consumers must use the header for the active ASIC generation.

## Risks And Edge Cases

- The chunk is not syntactically or semantically standalone. It starts inside the `COMPUTE_RELAUNCH2` definition and ends inside `CP_GFX_HQD_IQ_TIMER`.
- A wrong mask or shift can silently program adjacent hardware fields. These errors are hard to detect at compile time because all definitions are plain preprocessor constants.
- Many register names are reused across AMD GPU generations with changed field placement or field availability. Copying values from another GC version is unsafe even when names match.
- Several fields control privileged, security, or stability-sensitive behavior: TMZ match/state, VMID/PASID, queue active/mapped/dequeue state, doorbell enable/offset, interrupt enables, error-halt/debug-disable bits, poison/parity injection, and clock/power gating overrides.
- Split address fields generally start at bit 2 for low address registers and use separate high registers. Consumers must preserve alignment and high/low composition.
- Interrupt-control and interrupt-status macros are similar but not interchangeable. Mixing enable bits with status bits can suppress interrupts or misread fault state.
- The `GC_CAC_IND_INDEX`/`GC_CAC_IND_DATA` pair exposes indirect access; incorrect ordering, locking, or index values in consumers can target the wrong indirect register.
- `CP_GFX_HQD_IQ_TIMER` is incomplete in this chunk. Any chunk-local analysis that expects both shifts and masks for that register will miss fields after line 12497.

## Unresolved Cross-Chunk References

- The beginning of `COMPUTE_RELAUNCH2` is before line 10040, so the full register heading and its `PAYLOAD`/`IS_EVENT` shift definitions are outside this chunk.
- The rest of `CP_GFX_HQD_IQ_TIMER` starts at line 12498 and includes additional shifts and all masks needed for a complete field definition.
- The CP/HQD block continues after this range, so later queue fields, HQ control/status, and other command-processor register definitions require subsequent chunk reports.
- Register address definitions are outside this `*_sh_mask.h` file and must be read from the corresponding GC 12.1.0 offset/header files.
- Runtime behavior depends on consumer code in AMDGPU/KFD v12.1 files. This chunk identifies the bitfield contract but does not show which fields each driver path actually programs.
- Hardware reset defaults and legal value ranges are not represented here except as mask widths; they must come from the generated register database, ASIC documentation, golden tables, or consuming driver code.


### chunk_1365b81ed988_0006 lines 12498-15126

# Chunk Research: chunk_1365b81ed988_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 12498-15126

## Scope

This chunk is a generated AMD GC 12.1.0 register field header section. It contains preprocessor constants for bit shifts and masks, not executable C logic. Consumers include this file to build, decode, or preserve fields in GPU command-processor, queue, graphics-pipeline, cache/GCR, DMA, scratch, performance-counter, and MES registers.

The range starts in the middle of the `CP_GFX_HQD_IQ_TIMER` field definitions and ends at the first `CP_MES_MCYCLE_LO__CYCLE_LO__SHIFT` macro, before that register's mask. Within the requested range there are roughly 483 register comment blocks, 1062 `__SHIFT` macros, and 1081 `_MASK` macros.

## APIs And Register Groups

The public API in this chunk is a flat macro namespace:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the field mask as a 32-bit hexadecimal constant with an `L` suffix.
- Register comment lines, such as `//CP_HQD_PQ_CONTROL`, delimit groups but do not define symbols.

The chunk begins with continued graphics HQD queue macros from the previous address block:

- `CP_GFX_HQD_*` queue status/control and MQD fields.
- Four `CP_DMA_WATCHn_*` watchpoint definitions, plus `CP_DMA_WATCH_STAT*`.
- Jump-table status, CP busy hysteresis, FED error-address, ring-buffer status, RCIU CAM data, timestamp offset, SDMA command-stream status, UTCL1 status, soft reset, and CPC graphics control fields.

It then defines multiple explicit address blocks:

- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cpphqddec` at lines 12908-13468: compute HQD/HPD queue state, MQD base, queue VMID, persistent state, priorities, quantum, packet queue and indirect-buffer pointers, doorbells, dequeue/offload/message state, scheduler/status/control registers, EOP rings, context-save state, GDS resources, HQD errors, AQL dispatch IDs, DDID counters, and kernel-dispatch base/control.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gfxdec0` at lines 13469-13641: graphics context and draw-state fields including coherent destination bases, pipe/ring/VMID, VGT draw/DMA/index/event/tessellation fields, shader stage enables, transform feedback, tessellation distribution, and LS/HS config.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvf_cpdec` at lines 13642-13913: PF/VF-visible command-processor control fields, especially MEC/ME reset/halt/step/cache invalidation controls and `CP_UNMAPPED_QUEUE0` through `CP_UNMAPPED_QUEUE63`, doorbell, and queue-bank hit masks.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvf_grbmdec` at lines 13914-13930: GRBM graphics control and nowhere register fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_cpdec` at lines 13931-14019: PF-only CP fetcher/DFY controls, status, address, sixteen data registers, and command size fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_cpphqddec` at lines 14020-14063: PF-only HPD/MES ROQ offsets and HPD status.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_gcrdec` at lines 14064-14178: GCR general controls, target disable/status bits, command status, TLB shootdown fields, and spare/credit fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gfxudec` at lines 14179-14998: user-config CP/VGT/PA/SC counters, scratch registers and atomics, append/fence/preop registers, CP ME/PFP DMA controls and addresses, indirect buffer and command buffer base/size fields, EOP done controls, DB buffer fields, coherency controls, RLC GPM perf counters, GRBM index, and GE/VGT draw primitive fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cprs64dec` at lines 14999-15126: start of MES RISC-style control/status registers, including program counter and interrupt vector starts, MES pipe control, pipe priorities, interrupt enable/pending fields, scratch index/data, instruction pointer, and machine-status/exception-address/cause registers.

## Control Flow

There is no runtime control flow in this header slice. The only ordering is generated declaration order:

1. A register comment names the active register.
2. One or more `__SHIFT` macros define field positions.
3. Matching `_MASK` macros define the bit masks for those fields.
4. Address-block comments reset the hardware-register namespace context for subsequent register groups.

Driver code elsewhere supplies the control flow by using these constants in read/modify/write paths, register dumps, queue setup, command submission, interrupt/error handling, preemption, debug, and reset sequences.

## State Model

The macros describe hardware state rather than mutating software state directly.

Important state represented in this chunk includes:

- Queue lifecycle: `ACTIVE`, `BUSY_GATE`, `QUEUE_IDLE`, `DEQUEUE_REQ`, suspend/dequeue pending bits, scheduler type, run-once/static queue flags, MES interrupt pipe selection, and concurrent process counts.
- Queue addressing and pointers: PQ/IB/EOP/context-save/KD base addresses, high address fields, read/write pointers, poll/report addresses, DDID read/write pointers, and dispatch ID counters.
- Memory and privilege attributes: VMID, IB VMID, VQID, TMZ, cache policy, scope, privilege state, KMD queue, EXE disable, and queue/message/offload processing flags.
- Error/status reporting: HQD UTCL1 source errors, AQL/SUA/EDC errors, watchpoint hit/stat fields, CP DMA translation error VMID/type fields, HPD and GCR status fields, sample/pipeline active bits, and coherency completion state.
- Engine control: ME/MEC/MES invalidation, reset, halt, step, pipe enable/disable, DFY enable/mode/LFSR controls, CP soft reset bits, and GCR command/status fields.
- Graphics draw state: VGT DMA base/size/index type, draw initiator, event initiator/address, shader stage enables, tessellation factors/distribution, transform feedback fields, primitive/index/instance counts, primitive ID reset, GE throttling, stereo, VRS rate, and GS fast-launch dimensions.
- Counters and scratch: VGT/PA/SC invocation and primitive counters, RLC GPM perf counters, CP scratch data/index and atomic scratch registers, append/fence registers, and MES machine counter/status placeholders.

## Dependencies

This chunk depends on generated-register-header conventions used throughout AMDGPU:

- Inclusion from an address header or driver source that knows the corresponding register offsets. This file provides masks and shifts only; it does not provide register addresses.
- Common AMDGPU bitfield helpers or open-coded expressions that combine masks and shifts, such as setting a value by shifting then masking, or extracting a field by masking then shifting.
- Hardware naming and semantics from the GC 12.1.0 register database. The header does not document enum values for multi-bit fields such as priority, cache policy, scope, interrupt type, queue size, or scheduler type.
- Neighboring chunks for complete register groups that are cut by this line range.

Major external consumers are expected to be CP/MES/HQD queue management, gfx ring setup, KFD compute queue setup, reset/debug code, register dump tooling, and low-level command processor DMA/coherency paths in the AMD DRM driver.

## Risks And Edge Cases

- The chunk starts mid-register: `CP_GFX_HQD_IQ_TIMER` has earlier field shifts outside this range. A merged report must combine with the previous chunk to avoid presenting an incomplete register.
- The chunk ends mid-register: `CP_MES_MCYCLE_LO__CYCLE_LO__SHIFT` appears here, but `CP_MES_MCYCLE_LO__CYCLE_LO_MASK` is in the following lines. Any per-file summary must reconcile this split.
- Many macros are mechanically similar but not interchangeable. For example, `CP_DMA_ME_SRC_ADDR_HI` includes translation-error fields while `CP_DMA_PFP_SRC_ADDR_HI` in this chunk exposes only address bits.
- Address alignment is encoded in masks and shifts. Several low-address fields start at bit 2, 3, 5, 8, or 12; callers must not treat all base-address fields as raw unshifted full 32-bit values.
- Some names expose generated spelling quirks, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE`. Consumers must use the exact macro spelling.
- Multi-bit fields lack local enum definitions. Incorrect literal values can compile cleanly while programming invalid queue priority, cache policy, scope, DMA selector, shader-stage, tessellation, or GCR command values.
- Status and control fields share some registers, especially GCR, HQD, ME/MEC/MES, and DMA registers. Read-modify-write code must preserve unrelated status/reserved bits where required by hardware.
- PF-only and PF/VF-visible blocks are adjacent. Code that runs in virtual-function contexts must not assume all similarly named CP/HQD/GCR fields are accessible.
- Full-width `0xFFFFFFFFL` masks are common; using signed `long` assumptions or narrower temporary types in consumers can produce portability or warning issues on nonstandard build configurations.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `CP_GFX_HQD_IQ_TIMER` and for the address-block context before line 12498.
- The following chunk is needed for the rest of `CP_MES_MCYCLE_LO` and subsequent MES counter/identity registers.
- Register offset definitions are not in this `_sh_mask.h` chunk; they should be resolved from the matching GC 12.1.0 offset/address header.
- Enum meanings for fields such as priority, scope, cache policy, queue size, doorbell mode/source, interrupt type, GCR source/control, DMA source/destination selectors, and shader/tessellation mode are outside this chunk.
- Actual read/write sequencing, locking, reset ordering, and privilege checks are implemented by AMDGPU/KFD driver code outside this generated header.


### chunk_c31a7180d826_0007 lines 15127-17748

# Chunk Research: chunk_c31a7180d826_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 15127-17748

## Scope and Role

This chunk is part of a generated AMD GPU GC 12.1.0 register shift/mask header. It contains preprocessor macro definitions only: register field `__SHIFT` constants and corresponding `_MASK` constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The visible macro API covers several hardware register families:

- `CP_MES_*`: MES RS64-like control/status registers, counters, interrupt data registers, doorbells, local aperture/base/mask registers, data-cache controls, exception status, and metadata controls.
- `CP_MEC_*`: MEC RS64 controls and status, including program counter/vector registers, pipe reset/active/halt/step controls, interrupt and pending interrupt registers, cache operation controls, GP registers, local aperture registers, and interrupt data registers.
- `CP_CPC_*` and `CP_GFX_RS64_*`: CPC instruction-cache operation fields and GFX RS64 interrupt, dcache, local aperture, exception, performance, timer, MIP, GP, instruction pointer, and data-cache aperture fields.
- `CPWD` address blocks: `CH*`, `CHA*`, `CHI*`, `CHC*`, `GLARB*`, `GLARBA*`, `GLARBC*`, and `GLARBI*` arbitration, credit, burst, repeater clock-gating override, status, and DCC-related fields.
- Performance monitor blocks: low/high counter data and selector registers for `CPG`, `CPC`, `CPF`, `GRBM`, `GE1`, `GE2_DIST`, `GC_EA_CPWD`, `CHC`, `GLARBA`, `GLARBC`, plus latency-stat and draw-window selection fields.
- Beginning of the `RLC_SPM_*` streaming performance monitor and accumulator register fields.

## APIs and Macro Patterns

The public API in this chunk is the set of `#define` names. Consumers are expected to include this header together with GC 12.1.0 register offset headers and use the macros to compose, extract, or test 32-bit register values.

Common patterns:

- Full-width data/counter registers use shift `0x0` and mask `0xFFFFFFFFL`, for example low/high cycle, timer, instruction-retired, vendor/architecture IDs, interrupt data, GP data, counter low/high, and RLC SPM data RAM fields.
- Narrow control fields are paired as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; callers typically shift field values by `SHIFT` and apply `MASK`.
- Status bits are single-bit masks for busy, full, done, armed, overflow, pending, halt, active, reset, enable, clear, and complete states.
- Repeated indexed register families are expanded as separate macro names rather than parameterized macros, for example `CP_MES_DOORBELL_CONTROL1` through `6`, `CP_MES_GP0` through `GP9`, `CP_GFX_RS64_DC_APERTURE0` through `15`, and performance counter selectors `0` through `3`.

No type checking or range validation is present in the macros. Correct use depends on callers writing values that fit the documented mask width and using matching register offsets from the companion offset header.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time textual substitution:

1. A C source file includes this generated header.
2. Preprocessor symbols from this chunk become available.
3. Driver code uses the symbols in register read/modify/write sequences, polling loops, or bitfield extraction.

Hardware-level sequencing is implied by register semantics. For example, cache invalidation fields have request and completion bits, doorbell controls have enable/hit fields, quantum registers expose timer expiry and enable fields, arbiter/status registers expose busy/stall/full fields, and SPM accumulator status fields expose completion/overflow/armed/in-progress states.

## State Represented

Although this chunk stores no software state, it maps many hardware state surfaces:

- MES/MEC/GFX RS64 execution state: counters, timers, instruction-retired counters, machine ID registers, interrupt-pending bits, exception status fields, program counter/vector fields, GP scratch/register windows, local aperture mappings, and cache operation status.
- Queue and dispatch control state: MES process quantum duration/scale/enable/timer-expired fields and MES doorbell offset/enable/hit fields.
- Cache and memory aperture state: data-cache base controls include `VMID`, cache policy, and scope fields; local and instruction aperture registers include base/mask/aperture/scope/temporal fields; many GFX RS64 data-cache aperture slots expose base, mask, and control fields.
- CPWD arbitration and fabric state: request/return arbiter busy bits, memory burst masks and controls, request/data credit fields, client free delays, fine-grain clock-gating override bits, GL2 stalls, request tracker stalls, DCC error codes, and DCC compression control bits.
- Performance-monitor state: counter low/high registers, event selector fields, counter modes, SPM modes, sample enable/state, latency-stat selectors, draw-object/window selectors, and GRBM user-defined busy masks.
- RLC SPM state: ring base/size/read/write pointers, segment thresholds/sizes, global/SE mux select address/data, user data, accumulation data/control RAM accessors, offset fields, and the first part of accumulation status bits through `SwaAccumArmed`.

## Dependencies and Integration Points

This header depends on the normal C preprocessor and the include guard defined earlier in the file. The macros in this chunk are not useful by themselves without:

- The companion GC 12.1.0 offset header, which provides register addresses for these field masks.
- AMDGPU register access helpers/macros elsewhere in the driver tree that use shift/mask pairs for read-modify-write and field extraction.
- Hardware documentation or generated register metadata that defines legal field values, reset values, and side effects. This chunk only encodes bit positions and masks.

The chunk is part of a much larger generated file, so macro families continue from earlier and later chunks. Naming consistency with adjacent chunks is the main integration contract.

## Risks and Edge Cases

- Chunk starts mid-family: line 15127 contains `CP_MES_MCYCLE_LO__CYCLE_LO_MASK`, while the corresponding comment and `__SHIFT` definition are immediately before this range. A merged report must include the preceding chunk to capture the complete `CP_MES_MCYCLE_LO` pair.
- Chunk ends mid-register: `RLC_SPM_ACCUM_STATUS` continues after line 17748 with additional masks, including masks for fields whose shifts are visible here and later status bits such as rearm and abort fields. The next chunk is required for the complete status register definition.
- Generated spelling must be preserved exactly. Several names contain hardware-metadata spellings such as `UNALIGNED_INSTRUTCION`; correcting these would break consumers that use the generated identifiers.
- Mask widths are not self-validating. A caller can pass values that overflow a field unless driver-side helpers or call sites mask appropriately.
- Some fields are labeled `RESERVED` or `DEPRECATED`; using them outside documented hardware flows may be unsafe even though macros exist.
- Many status/control bits likely have write-one, sticky, clear-on-read, or hardware-owned semantics, but this header does not specify side effects. Callers must rely on register programming guides or established driver code.
- Repeated aperture and performance-counter blocks invite off-by-one or wrong-instance errors because the generated API exposes many nearly identical names.
- Some controls affect low-level scheduling, cache invalidation, clock gating, compression, and performance sampling. Incorrect bit composition can hang queues, misconfigure apertures, or corrupt performance data.

## Unresolved Cross-Chunk References

- Earlier chunk: completes `CP_MES_IC_OP_CNTL` and starts `CP_MES_MCYCLE_LO`; needed for the full beginning context of this chunk.
- Later chunk: completes `RLC_SPM_ACCUM_STATUS` and continues into `RLC_SPM_ACCUM_CTRL`; needed for the full RLC SPM accumulator state/control story.
- Companion offset/default headers are outside this chunk and are needed to map these bitfields to actual MMIO register addresses and reset values.
- Actual driver call sites are outside this generated header; this chunk does not reveal which fields are actively programmed, polled, or unused for GC 12.1.0 devices.


### chunk_0946d6fdcf3a_0008 lines 17749-20304

# Chunk Research: chunk_0946d6fdcf3a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 17749-20304

## Scope

This chunk is a middle slice of the generated AMD GC 12.1.0 register shift/mask header. It contains only preprocessor constants for hardware register bitfields: `__SHIFT` macros for least-significant bit positions and `_MASK` macros for packed field masks. There are no C functions, structs, enums, includes, executable statements, or local storage in this range.

The range starts inside the `RLC_SPM_ACCUM_STATUS` field table, after the earlier status-field shift definitions, and ends inside `RLC_GFX_IH_CLIENT_SE_STAT_H`, before the `SE7_*` masks and the following SDMA interrupt-handler status table. Both ends are cross-chunk continuations.

Visible address-block transitions split the chunk into generated register groups for:

- RLC SPM accumulator, SPM/RSPM request/return, perfmon, and SPM status fields.
- GCR and CHA performance-counter select fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gdfll_xvmin_xvmin_xvmin_reg_blk`: `XVMIN_XVMIN_WR_DATA`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_hypdec`: RLC GPU IOV, SDMA, scheduler, hypervisor semaphore, GPM/LX6/SRM memory windows, GTS offsets, hash/pipe steering, and user-disable fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cphypdec`: CP hypervisor, PFP/ME/MEC/MES microcode, instruction-cache, data-cache, base, bound, checksum, and version fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbm_hypdec`: GRBM indexed access and SE/SA remap controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcdec`: RLC control, timers, interrupts, clock gating, power gating, doorbells, SERDES, SRM, UTCL1, SPP profiling, residency counters, and GFX IH client fields.

## APIs And Data Defined

The visible API is the macro namespace exported by this generated header. In this line range there are 2,134 `#define` lines: 1,063 `__SHIFT` definitions and 1,091 `_MASK` definitions, with many `RESERVED` fields preserved as named hardware bit ranges.

Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit register mask.

Major visible register families include:

- `RLC_SPM_ACCUM_*`, `RLC_SPM_*`, and `RLC_PERF*`: accumulator control/status/mode, sample thresholds, data RAM count/regions, SPM pause/status, clock counters, trigger values, global user data, RSPM request/return op/data fields, command acknowledge states, and low-level RLC perfmon selectors.
- `GCR_PERFCOUNTER*` and `CHA_PERFCOUNTER*`: performance counter select/control fields with `PERF_SEL`, `CNTR_MODE`, instance, clear, increment, and enable-style fields.
- RLC GPU IOV and virtualization support: `RLC_GPU_IOV_VF_ENABLE`, `RLC_GPU_IOV_CFG_REG*`, SDMA status/busy status, VF doorbell status/set/clear, VF masks, scheduler registers, active function ID, VM busy status, SMU/RLC responses, virtual reset request, and hypervisor semaphores.
- RLC firmware and internal memory access windows: `RLC_GPM_UCODE_*`, `RLC_GPM_IRAM_*`, `RLC_LX6_DRAM_*`, `RLC_LX6_IRAM_*`, `RLC_GPM_SCRATCH_*`, `RLC_SRM_DRAM_*`, and `RLC_SRM_ARAM_*`.
- CP hypervisor and microcode fields: context range base/end, PFP/ME/MEC microcode address/data windows, RAM read/write address windows, checksums, instruction-cache base/control/op-control fields, MES instruction/data base and bounds, and RS64/MEC base/bound fields.
- GRBM and topology controls: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GC_IH_COOKIE_0_PTR*`, `GRBM_SE_REMAP_CNTL`, `GRBM_SA_REMAP_CNTL`, `GLARB_*`, `CH_*`, and user SA/HBM disable fields.
- RLC core state: `RLC_CNTL`, `RLC_STAT`, active mask, SE status, refclock timestamps, GPM timers, legacy and main interrupt status/clear, MGCG controls, MCA interrupt controls, clock count controls/status, RLCG/RLCV doorbell controls/status/data/ranges, and GPU clock count capture fields.
- RLC power, clock, and low-power controls: `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL*`, `RLC_CGCG_RAMP_CTRL`, dynamic/static power-gating status and requests, always-on WGP masks, max WGP count, auto power-gating control, and residency counters.
- RLC data-path/debug helpers: SERDES read/mask/control/data/busy fields, GPM general registers, GPR registers, SRM command/status/indexed access, UTCL1 control/status/error fields for LX6/SPM/GPM/SRM/DMA/DLG, R2I controls, and spare interrupt fields.
- Shader profiling and private status: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_*`, inflight read address/data, profile info, global shader ID and valid bits, SPP status, private status levels, stall-state update, PBB info, and reset fields.
- Residency and interrupt-handler client fields: power/clock/deep-sleep/ULV/PCC/general residency counter control, event counters, ref counters, `RLC_GFX_IH_CLIENT_CTRL`, arbiter status, and low/high SE client status through `SE6_RESERVED_MASK`.

## Control Flow

There is no direct runtime control flow in this chunk. The constants become compile-time inputs to AMD GPU register access paths.

Typical consumer flow is:

1. GC 12.1.0 implementation code includes this header with the matching offset header.
2. Driver code or helper macros refer to symbolic field names directly, through `REG_SET_FIELD`/`REG_GET_FIELD`, raw `*_MASK` checks, or shifts while building MMIO values.
3. The compiled field constants determine which bits are read, cleared, set, waited on, or decoded in memory-mapped GC registers.
4. Runtime behavior occurs in the including amdgpu/amdkfd code, not in this generated header.

Because the header is field-layout data, control-flow risk is indirect: a wrong field constant compiles cleanly but can make consumer code poll the wrong status bit, enable the wrong RLC/CP mode, clobber adjacent reserved bits, or acknowledge the wrong interrupt/error condition.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its state effects are hardware-facing through consumers:

- RLC SPM fields affect performance-monitor accumulation, sample requests, SPP/SPM/SWA modes, rearm/start/reset strobes, SPM pause state, clock counters, and RSPM request/response status.
- GPU IOV fields affect VF enablement, scheduler state, active function IDs, VF doorbell state, SDMA busy/status reporting, virtual reset signaling, and SMU/RLC command responses.
- GPM/LX6/SRM memory window fields select firmware, scratch, DRAM, ARAM, IRAM, and microcode address/data registers used by RLC firmware loading or diagnostics.
- CP microcode and cache fields affect hypervisor-visible PFP/ME/MEC/MES firmware upload, checksum/version reporting, instruction-cache base/control, data-cache base, and bound programming.
- GRBM/GLARB/CH fields affect graphics index/control shadow-register access, SE/SA remapping, pipe steering, hash configuration, local cache behavior, AID selection, and user-disabled SA/HBM state.
- RLC core fields affect enablement, status decode, thread timers, interrupt reporting/clearing, clock gating, power gating, GPU clock count capture, doorbell setup/status, SERDES indexed access, and UTCL1 error/status reporting.
- SPP and IH-client fields expose shader profiling control/status and graphics interrupt-handler client buffering, protocol-error, overflow, mask, clear, arbiter, and halt controls.
- Residency counter fields expose reset/enable/ack/overflow controls and raw event/reference counters for power, clock, deep-sleep, ULV, PCC, and general residency domains.

## Dependencies

- The file-level include guard `_gc_12_1_0_SH_MASK_HEADER` is opened near the top of the source file and closed after later chunks.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` supplies register addresses and base-index macros. This chunk only supplies field layouts.
- In-tree include sites for this GC 12.1.0 mask header include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12_1.c`
- Consumers commonly use AMD register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct `*_MASK` tests/updates, and `1 << *__SHIFT` expressions.
- Hardware meaning depends on the ASIC register database that generated the header. The generator and the register database are not visible in this chunk.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Manual edits to any shift or mask can silently corrupt MMIO packing.
- Shift/mask pairs must stay consistent. For a single-bit field, the mask should equal `1 << shift`; for wider fields, the mask should cover the full intended bit range at that shift. Dense packed fields such as GRBM remap controls, doorbell controls, timer controls, and IH client status fields are especially sensitive.
- `RLC_SPM_ACCUM_CTRL__StrobeStartSpm__SHIFT` is `0x4` while `RLC_SPM_ACCUM_CTRL__StrobeStartSpm_MASK` is `0x000000F0L`, so consumers must treat it as a 4-bit field, not a single-bit strobe.
- Reserved fields are still part of the generated ABI. Consumers should avoid writing nonzero values unless hardware documentation explicitly requires it, and regeneration should preserve reserved masks to avoid accidentally shifting adjacent named fields.
- Status, clear, ack, overflow, and busy fields are mixed with ordinary control fields. Examples include `RLC_GPM_TIMER_STAT`, `RLC_GPM_LEGACY_INT_CLEAR`, MCA interrupt controls/info, doorbell hit/status fields, residency `*_ACK`/`COUNTER_OVERFLOW`, and IH client protocol/overflow/error-clear bits. Misclassifying these can lose events or produce ineffective polling.
- Multi-instance families must remain aligned: SDMA0-7 status pairs, SE0-7 IH client status fields, GPM timer 0-4 bits, doorbell 0-3 data registers, CP PFP/ME/MEC/MES mirrored base/control fields, and residency domains follow repeated layouts where copy/paste or token substitution errors may still compile.
- Virtualization and hypervisor-visible fields are high blast-radius constants. Incorrect IOV, VF, scheduler, virtual reset, CP hypervisor microcode, or RLC response masks could affect SR-IOV isolation, scheduling, or firmware handoff behavior.
- Numeric constants use a trailing `L`; formatting or generator changes should preserve integer-width expectations for Linux C preprocessor expressions.

## Unresolved Cross-Chunk References

- Lines before 17749 contain the start of the file, the include guard, earlier GC register families, and the beginning of `RLC_SPM_ACCUM_STATUS`, including shifts for `NumbSamplesCompleted` through `SwaAccumArmed`.
- Lines after 20304 contain the remaining `RLC_GFX_IH_CLIENT_SE_STAT_H` masks for `SE7_*`, the following `RLC_GFX_IH_CLIENT_SDMA_STAT` and other IH/SPM mask tables, later GC 12.1.0 register families, and the final `#endif`.
- The matching register offset macros are outside this chunk, so absolute MMIO addresses and base-index pairing cannot be derived from this slice alone.
- The runtime code paths that include and consume these field macros are outside the chunk. Field intent here is inferred from generated names, repeated layout patterns, and local address-block comments.
- The authoritative generated-register source is not visible, so this report cannot validate hardware intent for field widths, reserved gaps, write-one-to-clear behavior, or status-vs-control semantics beyond the local macro names.


### chunk_a991c4441220_0009 lines 20305-22811

# Chunk Research: chunk_a991c4441220_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 20305-22811

## Scope

This chunk is a middle slice of the generated GC 12.1.0 register shift/mask header. It contains only C preprocessor constants for register bit fields: `*_SHIFT` values and `*_MASK` values grouped by `//REGISTER_NAME` comments.

The requested range starts inside the prior `RLC_GFX_IH_CLIENT_SE_STAT_H` register group, showing only the final SE7 mask definitions from that group before the first complete local group, `RLC_GFX_IH_CLIENT_SDMA_STAT`. It ends inside the `GFX_IMU_SCRATCH_*` register sequence after the first two `GFX_IMU_SCRATCH_9` field definitions. The range has 2,507 lines, 2,148 `#define` lines, and 345 comment/address-block lines.

Major visible areas are:

- RLC interrupt-handler client status fields for SDMA, other/FED clients, 22-beat UTCL2 status, and arbiter grant state.
- RLC SPM indirect delay/block-enable registers, sample counters, SPM memory-client control, interrupt control/status/info fields, and SPM/SQTT mode bits.
- RLC LX6/Xtensa-style core control, status, firmware status/version, fault, interrupt-vector force/clear, interrupt muxing, and doorbell monitoring/range/control/status/data fields.
- RLC safe-mode, SMU message/command/argument, GPM/SRM command, IMU bootload address/size/misc/reset-vector fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcsdec` RLC secure decode fields for exceptions, fences, clock/power gating, GPM, page-gating, interrupts, bootload status, idle/busy status, general scratch-style registers, GCR, UTCL2, IMU/RLC messaging, SDMA interrupts, IH/FED status, memory FED, and ROM/decoder end markers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvfdec_rlc` PF/VF-facing RLC safe mode, SPM, CSIB, scheduler/EOF/spare interrupt, and VFI access fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pwrdec` clock-gating and power-control fields for GRBM/GLARB busy masks, CGTT clocks, ICG controls, HBM/LPDDR disables, and GLARB overrides.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pspdec` and `cp_pspdec` fields for security/firewall/PSP debug and CP debug indexed data access.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_ch_pwrdec` command-processor/CH clock-gating override fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imudec` GFX IMU C2P message registers 0-47, message flags, access control, IRQ/mutexes, IMU/RLC command-data/status, SOC request/data/address, VF control, and scratch registers 0-9.

## APIs And Data Defined

- The public API is macro-only. Consumers include this file and use token-pasted names such as `RLC_RLCS_BOOTLOAD_STATUS__BOOTLOAD_COMPLETE_MASK` or `RLC_SPM_MC_CNTL__RLC_SPM_VMID__SHIFT`.
- Each field usually has a pair of macros: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The shift is the low bit position; the mask is the field bitmask within a 32-bit MMIO register.
- Many single-field data registers expose full-width `DATA`, `CMD`, `STATUS`, `VERSION`, `FAULT_INFO`, or address fields with shift `0x0` and mask `0xFFFFFFFFL`.
- Repeated packed-status fields use regular bit layouts. For example, `RLC_GFX_IH_CLIENT_SDMA_STAT` packs SDMA0-SDMA3 in byte lanes, each with a four-bit buffer level plus loading, protocol-error, overflow, and reserved bits.
- RLC IMU/RLC mailbox groups define data payload registers, command/control words, busy/error/done/toggle status bits, and two-bit mutex fields.
- `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47` are homogeneous 32-bit data registers. `GFX_IMU_C2PMSG_ACCESS_CTRL0` and `GFX_IMU_C2PMSG_ACCESS_CTRL1` define compact three-bit access fields covering individual or grouped C2P message registers.
- The generated comments introduce address-block boundaries, but this file does not define register offsets. Offsets for these names live in the matching `gc_12_1_0_offset.h` header.

## Control Flow

There is no executable control flow, branching, function call, or inline helper in this chunk. The constants shape control flow indirectly through callers that read, write, poll, or update GC MMIO registers.

The typical consuming flow is:

1. A v12.1 amdgpu or KFD source file includes `gc/gc_12_1_0_offset.h` and this `gc/gc_12_1_0_sh_mask.h`.
2. Code computes a register address using offset macros such as `regRLC_RLCS_BOOTLOAD_STATUS` or `regRLC_SPM_MC_CNTL`.
3. Code uses `REG_GET_FIELD`, `REG_SET_FIELD`, direct masks, and shifts from this header to test or compose field values.
4. The computed values are passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_NO_KIQ`, or related SOC15 helpers.

Visible examples in nearby v12.1 code include `gfx_v12_1.c` polling `RLC_RLCS_BOOTLOAD_STATUS__BOOTLOAD_COMPLETE`, programming `RLC_SPM_MC_CNTL__RLC_SPM_VMID`, and checking `RLC_RLCS_FED_STATUS` SDMA FED error fields. `imu_v12_1.c` includes this generated header for GC 12.1.0 IMU support, although the visible early load path mostly writes IMU RAM offset registers not covered by this chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Consumer-visible state represented here includes interrupt-handler FIFO levels/errors, RLC core run/reset/status bits, firmware and bootload status, interrupt vectors, doorbell configuration and status, safe-mode handshakes, SMU/SRM/GPM command mailboxes, SPM programming state, GRBM idle/busy state, page-gating state, SDMA/IH/FED error and interrupt state, security/firewall violation status, clock-gating overrides, and GFX IMU mailbox/scratch/SOC request state.
- Several fields are handshake-oriented rather than plain configuration: safe-mode `CMD`/`MESSAGE`/`CMD_STATUS`, bootload `BOOTLOAD_COMPLETE`/error bits, IMU/RLC busy/error/message-done/toggle bits, mutex fields, SOC request busy/error bits, and interrupt force/clear vectors.
- Packed status registers require exact masks. A wrong field width can misreport a neighboring bit as an error, busy state, power state, interrupt, or reserved value.
- Full-width message, command, scratch, and data macros intentionally expose all 32 bits; their semantics are determined by firmware protocols or adjacent driver code, not by this header.

## Dependencies

- Matching offsets come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`; this chunk provides field layout only.
- Direct include consumers of this GC 12.1.0 mask header include `amdgpu/gfx_v12_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, and KFD v12.1 queue/MQD management code.
- Register access depends on AMDGPU/SOC15 helper macros such as `SOC15_REG_OFFSET`, `GET_INST`, `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- Firmware and microcontroller protocols are external dependencies for many command/message fields: RLC firmware, IMU firmware, SMU/PSP interfaces, and CP/MES/MEC debug access paths interpret the 32-bit payload values.
- Address-block comments indicate generated ASIC database structure, but the generator and source register database are not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can cause a driver to poll the wrong completion bit, clear the wrong interrupt, mis-detect a FED/SDMA error, or program an adjacent hardware control bit.
- Macro names are API. AMDGPU code commonly builds field names through token-pasting macros, so renaming or changing suffix conventions can break compilation even if values are unchanged.
- Reserved fields are still represented by masks. Consumers should not infer writability from the presence of a reserved mask; write paths should preserve reserved bits unless hardware documentation says otherwise.
- Several groups are repeated and visually regular, such as SDMA lanes, C2P message registers, general registers, GCR data, scratch registers, and interrupt vectors. Copy/paste or generation drift in one member may compile cleanly while corrupting a single hardware lane.
- This chunk includes security/firewall and PSP debug-related fields. Misprogramming access-level, CAM, IOV, or firewall status fields can have security, virtualization, or isolation consequences beyond a local graphics fault.
- Handshake fields are timing-sensitive in consumers. For example, busy/error/done/toggle and safe-mode status bits must be interpreted according to the owning firmware or microcontroller protocol, not just as independent booleans.
- The line range is not a standalone syntactic unit: it starts after the register comment for `RLC_GFX_IH_CLIENT_SE_STAT_H` and ends before the rest of the `GFX_IMU_SCRATCH_*` sequence.

## Unresolved Cross-Chunk References

- Lines before 20305 contain the start of `RLC_GFX_IH_CLIENT_SE_STAT_H`, including the SE4-SE7 shift definitions and earlier mask fields. This chunk only sees the final SE7 mask tail.
- Lines after 22811 continue `GFX_IMU_SCRATCH_9` and likely the remaining GFX IMU scratch/message or later register groups; this chunk cannot verify the full scratch sequence or file closing guard.
- The corresponding `reg*`/`mm*` offset macros are outside this file chunk in `gc_12_1_0_offset.h`, so absolute MMIO addresses and base indexes cannot be resolved here.
- Runtime meaning for command/message payloads is split across driver code and firmware interfaces. The field names expose transport and status bits, but not command enumerations or mailbox payload schemas.
- Generated register-map correctness cannot be proven from this chunk alone; it depends on the external ASIC register database and consistency with adjacent generated GC 12.1.0 headers.


### chunk_8f11497cfd26_0010 lines 22812-25190

# Chunk Research: chunk_8f11497cfd26_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 22812-25190

## Scope

This chunk is part of a generated AMD GC 12.1.0 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, or runtime side effects in this line range.

The public API surface is the macro naming convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are intended to be paired with register-address macros from the matching offset header and consumed by AMDGPU/KFD code that reads, writes, packs, or tests MMIO register fields.

## Major Register Groups

### GFX IMU and RLC interface, lines 22812-23511

This section continues the `GFX_IMU_*` register block. It starts mid-definition with `GFX_IMU_SCRATCH_9__DATA_MASK`; the corresponding `GFX_IMU_SCRATCH_9__DATA__SHIFT` is before the chunk.

Covered IMU state and control fields include:

- Scratch registers `GFX_IMU_SCRATCH_10` through `GFX_IMU_SCRATCH_15`, each exposing a full-width `DATA` field.
- Firmware/global timestamp registers: `GFX_IMU_FW_GTS_LO/HI`, `GFX_IMU_GTS_OFFSET_LO/HI`, and `GFX_IMU_RLC_GTS_OFFSET_LO/HI`.
- Interrupt controller fields: `GFX_IMU_CORE_INT_STATUS`, `GFX_IMU_PIC_INT_MASK`, `GFX_IMU_PIC_INT_LVL`, `GFX_IMU_PIC_INT_EDGE`, `GFX_IMU_PIC_INT_PRI_0` through `_7`, `GFX_IMU_PIC_INT_STATUS`, `GFX_IMU_PIC_INTR`, and `GFX_IMU_PIC_INTR_ID`.
- Interrupt-handler metadata: `GFX_IMU_IH_CTRL_1/2/3` and `GFX_IMU_IH_STATUS`, including context, ring, VM, VF, and source ID fields.
- Clocking, doorbell, RLC, DPM, and fence controls: `GFX_IMU_CLK_CTRL`, `GFX_IMU_DOORBELL_CONTROL`, `GFX_IMU_RLC_CG_CTRL`, `GFX_IMU_RLC_THROTTLE_GFX`, `GFX_IMU_RLC_RESET_VECTOR`, `GFX_IMU_RLC_OVERRIDE`, `GFX_IMU_DPM_CONTROL`, `GFX_IMU_FENCE_CTRL`, and related counters/logging registers.
- IMU core debug/control state: `GFX_IMU_PROGRAM_CTR`, `GFX_IMU_CORE_CTRL`, and `GFX_IMU_CORE_STATUS`.
- Power/reset/isolation controls: `GFX_IMU_PWROKRAW`, `GFX_IMU_PWROK`, `GFX_IMU_GAP_PWROK`, `GFX_IMU_RESETn`, `GFX_IMU_GFX_RESET_CTRL`, `GFX_IMU_VDCI_RESET_CTRL`, and `GFX_IMU_GFX_ISO_CTRL`.
- Timer registers for timer 0 and timer 1, including control, compare auto-increment, interrupt enable, compare values, and current value.
- IMU memory access windows: `GFX_IMU_D_RAM_ADDR/DATA`, `GFX_IMU_I_RAM_ADDR/DATA`, `GFX_IMU_RLC_RAM_INDEX`, `GFX_IMU_RLC_RAM_ADDR_HIGH/LOW`, and `GFX_IMU_RLC_RAM_DATA`.
- The `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imu_pspdec` address block starts at line 23494 and defines RLC bootloader address/size plus IMU instruction RAM fields.

`GFX_IMU_FUSESTRAP` appears as a comment without visible field macros in this chunk.

### GRBMH block, lines 23512-23807

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmhdec` address block defines GRBMH control, status, clock-gating, reset, error, and sync fields:

- `GRBMH_CNTL` exposes read timeout and last-read-error reporting.
- `GRBMH_INTF_CNTL` can disable RSMUSE and GRBM paths.
- `GRBMH_STATUS` maps clean/busy state for major graphics units such as SC, DB, CB, UTCL1, TCP, GL1/GL2, GE, RLC, WGS, PA, TA, SX, and SPI.
- `GRBMH_FGCG0_TARG`, `GRBMH_FGCG1_TARGVF`, and `GRBMH_FGCG2_MISC` provide many fine-grain clock-gating target bits.
- `GRBMH_SOFT_RESET` exposes soft reset bits for graphics sub-blocks.
- `GRBMH_READ_ERROR` and `GRBMH_INVALID_PIPE` describe captured fault address/requester/pipe metadata.
- `GRBMH_SYNC` exposes perfmon and graphics sync bits.

### GE and PA block, lines 23808-23971

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` address block covers geometry and primitive assembly/scan-converter controls:

- `GE_RATE_CNTL_1` and `GE_RATE_CNTL_2` define per-stage rate-control timing/mode fields for LS/HS/ES/GS and merged shader modes.
- `CC_GC_SHADER_ARRAY_CONFIG` exposes inactive WGP bits.
- `GE_SE_CNTL_STATUS`, `GE_SPI_IF_SAFE_REG`, and `GE_PA_IF_SAFE_REG` provide busy/status and safe-register interface fields.
- `PA_CL_ENHANCE` is a dense configuration register for clipping, NGG, debug selection, rate control, clock overrides, and spare bits.
- `PA_CL_RESET_DEBUG`, `PA_PH_DEBUG_CNTL`, and `PA_SC_DEBUG_CNTL` expose debug, clear, event history, and event filter fields.
- `PA_SU_CNTL_STATUS`, `PA_CL_CNTL_STATUS`, and `PA_SC_FIFO_DEPTH_CNTL` expose busy/FIFO status or control fields.

### SQ and SQC block, lines 23972-24626

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_sqdec` address block defines shader queue and shader cache configuration:

- `SQ_CONFIG` controls shader queue behavior such as SGPR persistence/kill, replay sleep count, illegal instruction/export/clause detection, issue behavior, and prefetch limiting.
- `SQC_CONFIG` describes instruction/data cache sizing, miss/hit FIFO sizing, invalidation behavior, bank forcing, clock disables, and GCR-related controls.
- `SQ_RANDOM_WAVE_PRI`, `SQ_FIFO_SIZES`, `SQ_ARB_CONFIG`, `SQ_DYN_VGPR`, and `SQ_PIT_WEIGHT` configure scheduling, queues, arbitration, VGPR behavior, and PIT weights.
- `SQ_DSM_CNTL` and `SQ_DSM_CNTL2` expose DSM stall/backpressure and error-injection controls.
- `SQG_*` status/config/UTCL0 fields cover SQ global status, GL1X controls, performance snapshot control, interrupt auto-mask/message control, VMID fault/error clear, PIT, retry thresholds, and work-slot status.
- `SQ_WATCH0` through `SQ_WATCH3` expose address/control watchpoint fields.
- `SQ_IND_INDEX`, `SQ_IND_DATA`, and `SQ_CMD` define indirect access and command fields.
- `SQC_WSM_CONTROL`, `SQC_PIT_CONTROL0/1/2`, `SQC_UTCL0_*`, `SQC_MISC_CONFIG`, and timeout registers cover work-slot management, throttling/PIT, UTCL0 fault/retry/control, clock gating, timeout configuration, and SIMD timeout status.

### SX debug block, lines 24627-25190

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shsdec` address block begins at line 24627 and defines SX debug/busy observation registers:

- `SX_DEBUG_BUSY` through `SX_DEBUG_BUSY_7` mostly expose one-bit valid/busy/free/scoreboard/request/blend/data-path state for color paths, requesters, DB interfaces, buffers, and blend queues.
- `SX_DEBUG_1` exposes local SX controls including color bypass, debug index, and power/performance related fields.
- `SX_DEBUG_BUSY_8` maps position-bank busy bits for banks 0 through 7 and values 0 through 3.
- `SX_DEBUG_BUSY_9` starts at line 25147 and maps index-bank busy bits. This register is incomplete in this chunk; only all shift definitions and the first eleven mask definitions through `IDX_BANK5VAL1_BUSY_MASK` are visible by line 25190.

## Control Flow and State

There is no C control flow in this chunk. The effective control flow is external: driver code includes this header and uses the constants to update hardware registers through MMIO helpers.

The represented state is hardware state, not in-memory software state. Fields can be grouped by likely usage:

- Control/configuration state: clock gating, reset, isolation, doorbell, RLC boot/RAM, DPM, timers, SQ/SQC cache and scheduler controls, PA/GE rate/debug controls.
- Status/observation state: busy, clean, interrupt status, IH busy, error/fault indicators, timeout status, SX debug busy signals.
- Address/data windows: IMU RLC RAM, IMU instruction/data RAM, indirect SQ access, watchpoint address registers.
- Interrupt state: PIC masks, levels, edges, priorities, pending status, interrupt ID, and IH metadata.

## Dependencies

- This header depends on the C preprocessor and the outer include guard defined at the top of `gc_12_1_0_sh_mask.h`, outside this chunk.
- It is normally paired with `gc_12_1_0_offset.h`, which supplies register addresses while this file supplies shifts and masks.
- Visible generated address-block comments tie these macros to GC 12.1.0 hardware blocks: IMU CPWD/PSP decode, GRBMH, PA decode, SQ decode, and SH/SX decode.
- Repository consumers found outside this chunk include AMDGPU/KFD source files such as `amdgpu/imu_v12_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/mes_v12_1.c`, and KFD queue/MQD management for v12.1.
- Some values correspond to semantic enum spaces in `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`, especially performance/debug selectors and SX-related enums, but this chunk itself only defines raw bit positions and masks.

## Risks

- This is generated hardware contract data. Manual edits can silently corrupt register programming even if the C code still compiles.
- Several masks occupy bit 31 and use the `L` suffix, for example `0x80000000L`. Consumers should keep using unsigned register-sized types and existing kernel bitfield idioms to avoid signedness surprises.
- Many fields are reserved, unused, spare, debug, reset, clock-gating, or error-injection controls. Writing them without hardware sequencing can hang, reset, isolate, or misconfigure graphics blocks.
- Status and control fields share the same macro style. Call sites must know register access semantics from hardware documentation or surrounding driver logic; the macros do not encode read-only, write-one-to-clear, sticky, or reset-default behavior.
- The chunk boundaries split register definitions. Tools that process only this chunk must not assume `GFX_IMU_SCRATCH_9` or `SX_DEBUG_BUSY_9` are complete.

## Unresolved Cross-Chunk References

- `GFX_IMU_SCRATCH_9__DATA__SHIFT` and the `//GFX_IMU_SCRATCH_9` comment are immediately before line 22812.
- `SX_DEBUG_BUSY_9` continues after line 25190 with the remaining mask definitions, and later chunks likely contain `SX_DEBUG_BUSY_10` and following SX debug registers.
- The outer file guard, copyright, and earlier address blocks are outside this chunk.
- Register address definitions are outside this file in the matching GC 12.1.0 offset header.
- Runtime interpretation depends on driver call sites and hardware documentation outside this generated mask header.


### chunk_92c7d99cc7bd_0011 lines 25191-27647

# Chunk Research: chunk_92c7d99cc7bd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 25191-27647

## Scope

This chunk is a contiguous slice of a generated AMD GPU register field mask header for GC 12.1. It contains only preprocessor comments and `#define` constants for register bit shifts and masks. There are no functions, structs, enums, inline helpers, storage objects, or runtime branches in the requested range.

The range starts in the middle of the `SX_DEBUG_BUSY_9` register block, covering only the trailing mask definitions for bank busy bits. It then covers complete field definitions for several SPI, TD/TA, DB/CB, RMI, UTCL1, and shader-program register blocks. The chunk ends in the middle of `SPI_SHADER_PGM_RSRC1_HS`: it includes all visible shift definitions and the first two mask definitions, while the remaining masks and the next HS resource register continue after line 27647.

## APIs And Data Contract

The exported interface is the C preprocessor namespace consumed by AMDGPU/KFD driver code. Each register field is encoded with one or both of these generated macros:

- `<REGISTER>__<FIELD>__SHIFT`: the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK`: the 32-bit field mask, usually emitted with an `L` suffix.

This header is designed for token-pasting helper macros such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(orig_val, reg, field, field_val)`, and `REG_GET_FIELD(value, reg, field)` from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`. For example, `REG_SET_FIELD(x, SPI_SHADER_PGM_RSRC1_PS, VGPRS, v)` expands through the `SPI_SHADER_PGM_RSRC1_PS__VGPRS__SHIFT` and `SPI_SHADER_PGM_RSRC1_PS__VGPRS_MASK` constants defined in this file.

The matching register-address contract is outside this file. The sibling `gc_12_1_0_offset.h` file defines `reg...` offsets such as `regSX_DEBUG_BUSY_10`, `regSPI_PS_MAX_WAVE_ID`, `regTD_CNTL`, `regDB_DEBUG`, `regRMI_GENERAL_CNTL`, `regUTCL1_CTRL_1`, and `regSPI_SHADER_PGM_RSRC1_HS`. Driver code needs both the offset header and this mask header to form correct MMIO register accesses.

Major register groups visible in this chunk include:

- `SX_DEBUG_BUSY_9` tail masks and the full `SX_DEBUG_BUSY_10` block for shader export busy/debug status.
- SPI debug, scratch, DSM/EDC, CU mask, crawler, lifetime, wave-count, trap-screen, load-balancer, and shader user-data/resource registers.
- `TD_*` and `TA_*` texture/depth or texture-address front-end control/status/debug fields.
- `DB_*`, `CB_*`, `CC_RB_*`, and `GB_*` depth/color/backend, address-configuration, cache, arbitration, clock-gating, and debug fields.
- `RMI_*` and `UTCL1_*` memory-interface, crossbar, UTCL1, scoreboard, XNACK, formatter, and status fields.
- Pixel, geometry, ESGS, and hull shader program resource, user-data, meshlet, request-control, and output-configuration fields.

Many data registers expose a single `DATA` or `MEM_BASE` field with mask `0xFFFFFFFFL`. Control/status registers expose packed bitfields where the mask must be used with the paired shift.

## Control Flow

There is no local control flow. The chunk influences runtime behavior only through compile-time macro expansion in consumers. The typical flow is:

1. A GC 12.1 AMDGPU or KFD source file includes `gc/gc_12_1_0_sh_mask.h`, usually along with related GC 12.1 offset definitions.
2. The source builds register values with helpers such as `REG_SET_FIELD`, extracts status with `REG_GET_FIELD`, or masks bits directly.
3. MMIO access helpers such as `WREG32`, `RREG32`, `WREG32_FIELD`, or SOC15-specific register helpers write or read the register identified by an offset macro from the offset header.
4. These constants determine which bits are preserved, cleared, shifted, interpreted as status, or programmed into hardware.

Because all behavior is mediated by macro expansion, mistakes in this chunk become compile-time constants in the driver. There are no local validation checks, range checks, or assertions in the header.

## State And Semantics

The state represented here is hardware register layout, not software-owned mutable state. Semantics are positional: a field name is meaningful only if its shift and mask match the GC 12.1 hardware specification and the corresponding address macro.

Important semantic clusters in this range:

- Debug and busy status fields, such as `SX_DEBUG_BUSY_10`, `SPI_DEBUG_BUSY`, `SPI_SLAVE_DEBUG_BUSY`, `TD_STATUS`, `TA_STATUS`, `DB_DEBUG*`, `RMI_GENERAL_STATUS`, and `UTCL1_STATUS`, expose pipeline/internal block activity and diagnostic signals.
- Programming/control fields, such as `SPI_GFX_CNTL`, `SPI_DEBUG_CNTL*`, `SPI_CONFIG_*`, `SPI_CREST_MODE`, `DB_EXCEPTION_CONTROL`, `DB_MEM_CONFIG`, `CB_HW_CONTROL*`, `RMI_*_CNTL`, and `UTCL1_*`, control GPU block behavior, debug options, arbitration, crediting, cache/clock-gating behavior, or memory-interface policy.
- Shader program fields, such as `SPI_SHADER_PGM_RSRC1_PS`, `SPI_SHADER_PGM_RSRC2_PS`, `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, and the beginning of `SPI_SHADER_PGM_RSRC1_HS`, define packed shader resource configuration including VGPR/SGPR counts, priority, float mode, privilege/debug/performance flags, LDS size, user SGPR counts, shared VGPR count, and related stage-specific controls.
- The repeated `SPI_SHADER_USER_DATA_*` and `SPI_SHADER_USER_ACCUM_*` macros expose stage-specific user data or contribution fields; their repeated structure is intentional and depends on exact register numbering from the offset header.

The line range includes several address-block comments. They identify the hardware decode region being described: the chunk moves from a CPWD/SDMA/SPI-adjacent region into `gfx_se_tpdec`, then `gfx_se_rbdec`, `gfx_se_spipdec2`, `gfx_se_rmidec`, `gfx_se_utcl1dec`, and finally `gfx_se_shdec`.

## Dependencies

Visible and nearby dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, which supplies the paired register offsets for the field macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD`, and `WREG32_FIELD_OFFSET`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, which provides SOC15 register access helpers that also use the `REG_FIELD_*` token-pasting contract.
- GC 12.1 consumers that include this header: `gfx_v12_1.c`, `mes_v12_1.c`, `soc_v1_0.c`, `sdma_v7_1.c`, `imu_v12_1.c`, `gfxhub_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `kfd_mqd_manager_v12_1.c`, and `kfd_device_queue_manager_v12_1.c`.
- Hardware documentation or the generator that produced this header. The chunk itself contains no derivation for why a field occupies a particular bit range.

## Risks And Edge Cases

- The chunk begins after the `SX_DEBUG_BUSY_9` shift definitions and after the first several masks for that register. A chunk-local reader sees only the tail of the block, so it cannot validate the full field set or ordering for `SX_DEBUG_BUSY_9`.
- The chunk ends before `SPI_SHADER_PGM_RSRC1_HS` is complete. Lines 27648 and later contain the remaining masks for fields already visible in this chunk, so the visible HS resource block is not a complete API surface.
- These names are consumed through token pasting. Renaming a register or field macro, changing the double-underscore convention, or omitting either the shift or mask half can break consumers at compile time.
- Wrong masks or shifts can silently program the wrong hardware bits. This is especially risky for shader resource fields, debug controls, clock-gating controls, memory-interface controls, and exception/trap-related fields because the register access code may still compile and run.
- Several fields are named `RESERVED`, `ECO_SPARE_*`, or debug-only. Software should be careful when writing them because reserved or spare bits may have ASIC-specific behavior not documented in this header.
- Full-width fields such as `DATA`, `MEM_BASE`, `CHECKSUM`, `CU_EN`, and mask values of `0xFFFFFFFFL` still depend on the correct register address and access method. A full-width mask does not make the register safe to write arbitrarily.
- The generated file lacks include-time feature guards for individual blocks inside the chunk; protection comes from using it only with the correct GC 12.1 ASIC path.

## Unresolved Cross-Chunk References

- The header guard, copyright, and earlier address blocks are outside this range.
- The complete `SX_DEBUG_BUSY_9` block starts before line 25191; earlier chunk context is needed to see all of its shift and mask pairs.
- The rest of `SPI_SHADER_PGM_RSRC1_HS` and the following `SPI_SHADER_PGM_RSRC2_HS` block continue after line 27647; later chunk context is needed for a complete HS shader resource view.
- The corresponding register offsets and base-index details are in `gc_12_1_0_offset.h`, not in this mask header chunk.
- Runtime behavior depends on driver sites that read or write these fields. This chunk identifies the constants, but the actual programming sequences, locking, sequencing constraints, and ASIC feature decisions live in the AMDGPU/KFD source files that include the header.


### chunk_1ac36f500fa4_0012 lines 27648-30195

# Chunk Research: chunk_1ac36f500fa4_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 27648-30195

## Scope

This chunk is a generated AMD GC 12.1.0 shift/mask header segment. It contains only C preprocessor `#define` constants for register bitfield shifts and masks; it defines no functions, structs, enums, storage, include guards, or executable statements.

The range starts in the middle of `SPI_SHADER_PGM_RSRC1_HS`, with the visible tail of its mask definitions, then covers shader, SPI arbitration, TCP watchpoint, DB depth/stencil, PA/SC viewport and rasterization, VRS, color blend, clipping, viewport transform, pixel-shader input, and pixel-shader interpolation/export-format fields. It ends after the complete `SPI_PS_INPUT_CNTL_23` field masks; `SPI_PS_INPUT_CNTL_24` begins on the next source line outside this chunk.

Visible address-block comments divide the chunk into:

- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec`
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tcpdec`
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxdec0`

Within the requested line window there are 2,139 `#define` lines and 400 visible register-comment groups.

## APIs And Macro Surface

The public API surface is macro-only. Each register field is exposed through the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with register offsets from `gc_12_1_0_offset.h` and AMDGPU register helper macros to compose, update, or extract MMIO bitfields.

Major visible macro families include:

- Hull/local shader state: tail masks for `SPI_SHADER_PGM_RSRC1_HS`, complete `SPI_SHADER_PGM_RSRC2_HS`, `SPI_SHADER_USER_DATA_HS_0` through `_31`, `SPI_SHADER_REQ_CTRL_LSHS`, and `SPI_SHADER_USER_ACCUM_LSHS_0` through `_3`.
- SPI arbitration and workload controls: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_0/1`, `SPI_WCL_PIPE_PERCENT_*`, per-VMID controls, compute queue reset, wavefront context-save, save/restore status, and DIDT configuration/type mask fields.
- TCP watchpoints: `TCP_WATCH0` through `TCP_WATCH3` address high/low and control fields for VMID, mode, mask, and validity.
- DB depth/stencil and shader export controls: `DB_RENDER_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, `DB_Z_INFO`, `DB_STENCIL_INFO`, depth/stencil read/write bases, GL1/cache temporal controls, depth bounds, count controls, VRS center locations, `DB_SHADER_CONTROL`, `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, alpha-to-mask, stencil reference/op/read/write masks, and blend constant registers.
- PA/SC viewport, scissor, clip, and rasterization controls: `PA_SC_VPORT_[0-15]_{TL,BR}`, screen/window/generic/viewport scissors, clip rectangles, edge rules, hardware screen offset, user clip planes `PA_CL_UCP_[0-5]_[XYZW]`, programmable near clip Z, raster config, tile steering override, cliprect extension, VRS override/rate/feedback surface controls, and screen extent controls.
- Viewport transform state: global and per-viewport `PA_CL_VPORT_{X,Y,Z}{SCALE,OFFSET}` and `PA_SC_VPORT_ZMIN/ZMAX_0` through `_15` field masks.
- Pixel shader input and interpolation/export state: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, shader index/position/Z/color export format registers, barycentric controls, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, and `SPI_PS_INPUT_CNTL_0` through `_23`.

Many registers are single-field full-width data registers using `DATA_REGISTER`, `VPORT_*`, `BLEND_*`, `BASE_256B`, or `ADDRESS` masks of `0xFFFFFFFFL`. Multi-field control registers use packed masks that describe bit placement only, not valid enumerant values.

## Control Flow

There is no runtime control flow in this chunk. The constants support external control flow in AMDGPU and KFD code that programs GC 12.1 hardware registers.

The implied consuming flow is:

1. A GC 12.1 source file includes `gc_12_1_0_offset.h` and this `gc_12_1_0_sh_mask.h` header.
2. Register helper macros paste or reference a register name to obtain the address macro and the matching `__SHIFT`/`_MASK` field constants.
3. Driver code builds bitfield values by shifting input values and masking them, or extracts hardware state by masking and shifting register reads.
4. The resulting register values are written through MMIO helpers such as SOC/IP register read/write/update paths.

The grouping reveals several hardware programming sequences, although this header does not implement them: shader resource and user SGPR setup, SPI request throttling/arbitration, watchpoint configuration, DB depth/stencil and export state programming, viewport/scissor/raster setup, VRS surface setup, and pixel-shader input interpolation table setup.

## State Represented

The chunk represents bit layout for hardware register state, not C storage:

- Shader state: HS resource sizing, scratch enablement, SGPR/user-data count, trap/exceptions, LDS/shared VGPR settings, shader user-data payload registers, and LSHS request throttling/user accumulation fields.
- Scheduling and debug state: SPI arbitration priority/duration, workload-control percentages, VMID debug controls, compute queue reset, context-save status, DIDT enablement, and TCP watchpoint address/control state.
- Depth/stencil state: render control/override bits, depth/stencil surface formats and base addresses, hierarchical and compression behavior, depth bounds, sample/count controls, stencil ref/op masks, alpha-to-mask, EQAA, and shader depth/export behavior.
- Raster and viewport state: screen/window/viewport scissors, clip rectangles, edge rules, raster configuration, tile steering, VRS controls and surface base/size information, user clip planes, programmable clip Z, viewport scale/offset values, and Z min/max ranges for 16 viewports.
- Pixel shader interface state: PS input enable/address bits, barycentric/interpolation controls, export format packing, and 24 visible PS input control entries with offset/default/flat-shade/primitive-attribute/FP16/validity fields.

The header does not encode access permissions, reset values, valid enum values, write-one-to-clear behavior, or read-only versus writable status. Names such as `*_STATUS`, `*_RESET`, `*_BASE`, `*_ENABLE`, `*_MASK`, `*_VALID`, and `RESERVED_FIELD_*` imply semantics that must be confirmed in register documentation or consuming code.

## Dependencies

- Matching register addresses are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`.
- Visible consumers include `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and `amdkfd/kfd_device_queue_manager_v12_1.c`.
- Register access depends on the AMDGPU/KFD MMIO helper layer and generated bitfield helpers/macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- Correctness depends on the external ASIC register specification or generator input used to produce both the offset header and this shift/mask header.
- Adjacent chunks are needed for source-contiguous register definitions because this requested range begins after the first `SPI_SHADER_PGM_RSRC1_HS` shift definitions and before later `SPI_PS_INPUT_CNTL_*` entries.

## Risks And Invariants

- The primary invariant is exact bit placement. A single incorrect shift or mask can compile cleanly while causing the driver to program the wrong hardware bits.
- Shift and mask pairs must stay synchronized. A correct-looking mask with a stale shift, or the inverse, will corrupt field composition and extraction.
- Token-pasting consumers rely on exact macro spelling. Renaming fields, changing instance numbers, or altering suffix order breaks compilation or register-table generation.
- Repeated register families are mechanically regular but not always identical. For example `SPI_PS_INPUT_CNTL_0` through `_19` include point-sprite texture fields, while `_20` through `_23` omit those visible `PT_SPRITE_TEX` fields. A report or refactor that assumes every PS input control slot has identical fields would be wrong.
- The 16-viewport blocks and 16 scissor blocks are highly repetitive. Copy/paste or generator errors in an instance suffix would compile but program the wrong viewport/scissor slot.
- Reserved-field masks are exposed like normal fields. Consumers must preserve or avoid reserved bits according to hardware rules; this header alone does not state those rules.
- Full-width floating-point/data fields such as viewport transforms, blend constants, depth bounds, and user clip planes have `0xFFFFFFFFL` masks. The header provides bit coverage only and does not indicate numeric encoding, NaN handling, signedness, or fixed versus float interpretation.
- Base-address split fields such as `*_BASE` plus `*_BASE_EXT`/`*_BASE_HI` require external address-width handling. This chunk gives the low/high field positions but not the complete address-composition contract.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `SPI_SHADER_PGM_RSRC1_HS`, including its comment and visible `__SHIFT` definitions before this range.
- Previous chunk: likely contains preceding shader program resource registers and context needed to compare HS field layout with neighboring shader stages.
- Next chunk: starts with `SPI_PS_INPUT_CNTL_24` and is needed to finish the PS input-control array beyond the 24 entries visible here.
- Next chunk: needed to determine whether later PS input controls continue the reduced `_20` through `_23` field shape or introduce further variants.
- External offset header: required to map every visible field group to concrete register addresses.
- External consumers: required to determine which fields are actively programmed for GC 12.1 and which are generated but unused, debug-only, reserved, or hardware-validation-only.


### chunk_ed7e6c7465d6_0013 lines 30196-32581

# Chunk Research: chunk_ed7e6c7465d6_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 30196-32581

## Scope

This chunk is a middle slice of the generated GFX 12.1.0 GC shader-mask header. It contains C preprocessor `#define` constants for register field shifts and masks. The range is data-only header content: there are no functions, structs, enums, inline helpers, branches, or executable statements.

The chunk begins inside the `SPI_PS_INPUT_CNTL_23` register definition, carrying only its trailing mask macros, then covers complete register-field blocks for late SPI pixel-shader inputs, SX blend/downconvert controls, CB blend and render-target state, PA clip/setup/scissor/rasterization state, DB/VGT/GE helpers, PA_SC HiZ/HiS/binning/AA/VRS state, repeated `CB_COLOR[0-7]` target state, and the start of the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_padec` address-block section. It ends immediately after the first `PA_SC_ENHANCE_3` shift macro.

## APIs And Data Defined

- The public API surface is a generated set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros hold bit positions, for example `SPI_PS_INPUT_CNTL_24__OFFSET__SHIFT 0x0` and `PA_SC_ENHANCE_2__NULL_PRIM_BREAK_BATCH_LIMIT__SHIFT 0x1b`.
- Mask macros hold unshifted register bit masks with an `L` integer suffix, for example `SPI_PS_INPUT_CNTL_24__OFFSET_MASK 0x0000003FL`, `CB_COLOR0_INFO__FORMAT_MASK 0x0000003FL`, and `PA_SC_ENHANCE_2__NULL_PRIM_BREAK_BATCH_LIMIT_MASK 0x38000000L`.
- The chunk has 2,179 visible `#define` lines. Most complete register blocks define each field twice: one shift macro and one mask macro.
- `SPI_PS_INPUT_CNTL_23` is partial in this chunk: only the trailing mask macros for `DEFAULT_VAL`, `FLAT_SHADE`, `ROTATE_PC_PTR`, `PRIM_ATTR`, `DUP`, `FP16_INTERP_MODE`, `USE_DEFAULT_ATTR1`, `DEFAULT_VAL_ATTR1`, `ATTR0_VALID`, and `ATTR1_VALID` are visible.
- `PA_SC_ENHANCE_3` is partial in this chunk: only `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT` is visible.

Major complete register families visible in the range:

- SPI pixel shader interpolation and scratch state: `SPI_PS_INPUT_CNTL_24` through `SPI_PS_INPUT_CNTL_31`, `SPI_BARYC_SSAA_CNTL`, `SPI_TMPRING_SIZE`, `SPI_GFX_SCRATCH_BASE_LO`, and `SPI_GFX_SCRATCH_BASE_HI`.
- SX shader export/color-output controls: `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- CB blend and color write controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_TARGET_MASK`, `CB_SHADER_MASK`, and `CB_COLOR_CONTROL`.
- PA clip/setup/raster state: point radius/size registers, `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_NANINF_CNTL`, line stipple, primitive filtering, over-rasterization, stereo, VRS, point/line size, scissor mode, and polygon offset fields.
- Geometry and VGT helpers: `GE_MAX_OUTPUT_PER_SUBGROUP`, `GE_SE_ENHANCE`, `VGT_REUSE_OFF`, `VGT_DRAW_PAYLOAD_CNTL`, `VGT_GS_MAX_VERT_OUT`, `VGT_GS_INSTANCE_CNT`, and `GE_NGG_SUBGRP_CNTL`.
- DB and PA_SC depth/raster backing state: `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `PA_SC_HIZ_*`, `PA_SC_HIS_*`, `PA_SC_HISZ_*`, `PA_SC_BINNER_*`, `PA_SC_NGG_MODE_CNTL`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, `PA_SC_SHADER_CONTROL`, and `PA_SC_SAMPLE_PROPERTIES`.
- Multisample and centroid programming: `PA_SC_AA_CONFIG`, `PA_SC_CENTROID_PRIORITY_0/1`, sixteen `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` blocks, and two `PA_SC_AA_MASK_*` blocks.
- Render-target surface state repeated for targets 0 through 7: `CB_COLORn_BASE`, `VIEW`, `VIEW2`, `ATTRIB`, `FDCC_CONTROL`, `ATTRIB2`, `ATTRIB3`, `BASE_EXT`, `INFO`, and `CB_MEMn_INFO`.
- PA_SC/VRS/enhancement controls in the later address block: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, and `PA_SC_ENHANCE_2`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor name resolution by downstream C code:

1. A GC 12.1.0 source file includes this header together with the matching register offset header.
2. Register programming code selects a symbolic register and field name, commonly through token-pasting macros.
3. The `__SHIFT` and `_MASK` constants are used to encode, decode, or update individual fields in a 32-bit register value before MMIO packet emission or register writes.
4. Hardware consumes the resulting register state in shader interpolation, primitive setup, rasterization, binning, blending, color target, compression, HiZ/HiS, VRS, and out-of-order PA_SC paths.

Bad constants in this chunk therefore affect execution indirectly: software will still compile and follow the same C control flow, but it can program the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware state registers. Consumers use them to form register values for GPU command streams or direct register programming.
- Visible state domains include pixel-shader input interpolation defaults, barycentric SSAA behavior, scratch/ring sizing, downconvert format mapping, blend optimization, render target blending, target write masks, clip/cull/VTE controls, vertex-output sideband enables, primitive filtering, line/point/stipple state, MSAA sample positions, binner thresholds, conservative rasterization, shader/raster arbitration, color target layout/compression/format metadata, temporal memory hints, VRS cache/surface controls, and PA_SC enhancement toggles.
- Repeated target blocks encode independent state for MRT/color targets 0 through 7. The field layouts are intentionally regular across instances, but each macro name is instance-specific and must not be collapsed unless consuming code already abstracts over target number.
- Many fields are single-bit disables/enables, while others are packed multi-bit fields such as color formats, blend functions, sample locations, binning limits, base-address fragments, and PA_SC threshold fields.

## Dependencies

- This header depends on C preprocessor inclusion by AMDGPU GC/GFX code. It provides no include guard or declarations in this specific range; the guard and top-level context are outside the chunk.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, which supplies register offsets/names corresponding to these field definitions.
- Consumers typically also depend on AMD register helper macros such as field-preparation, field-update, and packet/register-table macros that paste register and field names into `__SHIFT` and `_MASK` symbols.
- Hardware semantics come from the GC 12.1.0 register specification or generator database, not from this header. The header only encodes numeric bit positions and masks.
- Neighbor ASIC headers for related GC versions may share similar register names, but this file is the GC 12.1.0 contract and should not be mechanically substituted with another version.

## Risks And Invariants

- The main invariant is exact fidelity to the generated register map. A one-bit error in either a shift or mask can silently corrupt register programming.
- For complete field definitions, shift and mask must agree. A mask should cover the bit range implied by the shift and field width; generated multi-bit fields such as sample locations, format fields, and binner thresholds are especially sensitive.
- Macro names are part of the API. Token-pasting consumers require exact spelling, register instance numbers, double-underscore placement, and `_MASK`/`__SHIFT` suffixes.
- Repeated blocks must remain instance-aligned. The `CB_BLENDn`, `SX_MRTn`, `CB_COLORn`, and `CB_MEMn` groups are highly repetitive, so copy/regeneration errors can compile while programming the wrong target or field.
- The `CB_COLORn_BASE` and `CB_COLORn_BASE_EXT` macros expose base-address fragments. Misencoding these fields can redirect render targets or compression metadata to the wrong memory.
- PA_SC and binner enhancement controls include many negative-sense fields named `DISABLE_*` plus reserved fields. Treating names as positive enables, or writing nonzero reserved bits without matching hardware guidance, can change rasterization, batching, synchronization, or performance behavior.
- Reserved/ECO/spare fields appear in `DB_HTILE_SURFACE`, `PA_SC_BINNER_CNTL_*`, `PA_SC_ENHANCE_1`, and `PA_SC_ENHANCE_2`. They should be preserved as generated and not repurposed without the authoritative register spec.
- This line range is not a standalone syntactic or semantic unit. It starts and ends in the middle of register groups, so chunk-local completeness checks must account for neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 30196 contain the earlier `SPI_PS_INPUT_CNTL_23` field shifts and the first mask macro(s); this chunk only sees its trailing masks.
- Lines after 32581 contain the remainder of `PA_SC_ENHANCE_3`, including its remaining shifts and corresponding masks.
- The opening license, include guard, and earlier generated context for `gc_12_1_0_sh_mask.h` are outside this range.
- The matching offset header and all C code that writes these registers are outside this chunk, so this report cannot verify which visible fields are actively used by AMDGPU paths.
- The register generator/source database and hardware reference material are not present here, so the reason for reserved bits, ECO spares, field gaps, and address-block transition at line 32395 remains external.


### chunk_475f7b5db209_0014 lines 32582-34997

# Chunk Research: chunk_475f7b5db209_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 32582-34997

## Scope

This chunk is a middle slice of the generated GC 12.1.0 shader-mask header. It contains C preprocessor constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include directives in this range.

The range begins inside the `PA_SC_ENHANCE_3` register definition: line 32581, just before the chunk, defines `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT`, while this chunk starts at `PA_SC_ENHANCE_3__ECO_SPARE2__SHIFT`. It then covers complete field/mask groups for multiple graphics address blocks, and ends inside the shift definitions for `WGS_COMPUTE_DISPATCH_INITIATOR` before that register's remaining shifts and all masks.

Visible address blocks include:

- pre-address-block PA/SC rasterizer and scan-converter controls through line 33106.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_sqdec`: SQ user/debug and shader memory-base fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_spidec`: SPI debug, arbitration, feature, resource-limit, PC config, and compute wavefront context-save status fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_utcl1dec`: UTCL1 control, FIFO, GCRD, and identity-mode fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_tcpdec`: TCP invalidate/status/control/cache/compression/hash/LDS fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_spidec`: per-CU SPI resource reserve and enable fields for CU 0 through CU 15.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_tcpdec`: TCP UTCL0 retry/thrashing, TXA, TCP credit, and congestion fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxudec`: graphics user/delegated register fields for rings, trap screens, thread trace userdata, caches, DB occlusion counters, SPI config/throttle, attribute ring, SQG events, launch guarantee, and SPI TCP control.
- The beginning of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`: early `WGS_COMPUTE_DISPATCH_INITIATOR` shift fields only.

## APIs And Data Defined

The public API surface is a large set of preprocessor macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros encode bit positions and bit masks for use with the matching GC 12.1.0 register-offset header and AMDGPU register access helpers.

Major visible register families include:

- PA/SC controls: `PA_SC_ENHANCE_3`, binner overrides, PBB override flags, DSM controls, tile steering, FIFO sizing, packer wave ID controls, ATM controls, force-EOV counts, binner event controls 0-3, binner timeout/perf controls, trap screen locks, `PA_PH_ENHANCE`, VRS/HIZ/HIS surface controls, HIZ/HIS debug fields, and `SC_MEM_SCOPE`.
- SQ and shader memory fields: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, shader TBA/TMA address halves, indirect index/data user fields, and user command fields.
- SPI debug and scheduling fields: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, `SPI_RESET_DEBUG`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `PC_CONFIG_CNTL_0`, `PC_CONFIG_CNTL_1`, and `SPI_COMPUTE_WF_CTX_SAVE_STATUS`.
- UTCL1 and memory translation controls: `UTCL1_CTRL_0`, `UTCL1_CTRL_2`, `UTCL1_FIFO_SIZING`, GCRD target disable/safe-credit fields, and `UTCL1_IDENTITY_MODE0` through `UTCL1_IDENTITY_MODE7`.
- TCP/TXA cache and memory-path fields: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `TCP_CNTL3`, `TCP_CREDIT`, `TCP_COMPRESSION_CNTL`, `TCP_ARB`, `TCP_UTCL0_CNTL1`, `TCP_UTCL0_CNTL2`, `TCP_UTCL0_STATUS`, RQID/hash controls, multiple `TCP_SET_HASH_MASK_*` registers, `LDS_CONFIG`, UTCL0 thrashing/retry timers, `TXA_CNTL`, `TXA_CNTL_AUX`, `TXA_STATUS`, `TXA_TDM_ARB_CNTL`, `TXA_TDM_CNTL`, `TCP_CREDIT2`, and `VC_CONGESTION_CONTROL`.
- Per-CU SPI reserve fields: `SPI_RESOURCE_RESERVE_CU_0` through `SPI_RESOURCE_RESERVE_CU_15` define per-CU resource reservation limits for VMID groups, GDS, LDS, and VGPRs; `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` define corresponding enable bits.
- GFXU-visible fields: VGT ring size/parameter fields, GE position/primitive ring base and size fields, PA line stipple and screen extent fields, P3D/HP3D/general trap screen controls, `SQ_THREAD_TRACE_USERDATA_0` through `_7`, `SQC_CACHES`, TA CS base address fields, DB occlusion counter low/high fields, SPI config controls, GS throttle controls, attribute ring base/size fields, SQG event enables, compute WGS enable, group launch guarantee controls, GOG allocation controls, and SPI TCP LDS partition controls.
- WGS dispatch fields at the tail: only the shift macros from `COMPUTE_SHADER_EN` through `SCALAR_L1_INV_VOL` are visible in this chunk.

Bitfield widths are encoded by masks rather than explicit constants. Single-bit flags use masks such as `0x00000001L`; multi-bit fields use contiguous masks such as `PA_SC_BINNER_CNTL_OVERRIDE__OVERRIDE_MASK 0xF0000000L`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS__CTX_SAVE_STATE_WAVEID_MASK 0xFFFF0000L`, and `SPI_CONFIG_CNTL_1__PS_GROUP_TIMEOUT_MASK 0xFF800000L`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is preprocessor declaration order, grouped by register comments and generated address-block comments.

The normal consuming flow is indirect:

1. AMDGPU or generated register-table code includes `gc_12_1_0_sh_mask.h` with the matching offset/header files for GC 12.1.0.
2. Code selects a symbolic register and field, then uses the `__SHIFT` and `_MASK` macros to pack, update, extract, or compare register values.
3. Register access helpers combine the field constants with MMIO reads/writes or packet/register programming paths elsewhere in the driver.

Because this file is data-only, any behavioral effect is caused by downstream code using these masks to program hardware fields. Incorrect values here can redirect or corrupt bitfield updates without creating local C control-flow changes.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. It defines compile-time constants that describe mutable GPU hardware state owned by consumers.

State represented by the visible fields includes:

- rasterization, scan conversion, binner, primitive packing, VRS, HIZ/HIS, trap-screen, and perf/debug state in PA/SC/PH blocks.
- shader/SQ debug state, shader memory base/configuration, and indirect user command/index/data selection.
- SPI wave scheduling, debug trapping, resource limiting, context-save status, per-CU reserve policy, launch guarantee policy, throttle state, attribute ring programming, and WGS-related dispatch state.
- UTCL1/TCP/TXA cache, translation, invalidation, retry, hash, compression, LDS partitioning, credit, and congestion controls.
- graphics ring base/size state, line stipple/screen extents, thread-trace userdata, SQC cache controls, TA base address state, and DB occlusion counter fields.

Several registers represent read-oriented status or counter state, such as `SQ_DEBUG_STS_GLOBAL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, `TCP_STATUS`, `TCP_UTCL0_STATUS`, `TXA_STATUS`, and DB occlusion count registers. Others represent write-oriented controls or tunables, such as invalidate bits, FIFO sizes, arbitration controls, retry thresholds, hash masks, reserve enables, and launch guarantee thresholds.

## Dependencies

- This header depends on exact generated GC 12.1.0 register naming. Token-pasting consumers require the register and field macro names to match companion offset headers and generated register lists.
- The companion offset header for the same ASIC family supplies the register addresses; this chunk only supplies field shifts and masks.
- Downstream AMDGPU code commonly uses these constants with helper macros that combine `(value << FIELD__SHIFT) & FIELD_MASK` or with register-update helpers that take mask/shift pairs.
- The address-block comments imply hardware IP dependencies on PA/SC, SQ, SPI, UTCL1, TCP, TXA, VGT, GE, DB, SQC, TA, and WGS units. The chunk does not define the units themselves or their MMIO base addresses.
- The constants are generated hardware contract data, so correctness depends on the external ASIC register database or generator that produced this file.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can silently program the wrong field while leaving compilation successful.
- Shift and mask pairs must remain aligned. For example, a field with `__SHIFT 0x10` must have a mask whose low set bit is bit 16; generated consumers may assume the pair is consistent.
- Single-bit and multi-bit fields share naming conventions. Consumers should not infer a boolean solely from the field name; the mask width is authoritative.
- Some field names include `RESERVED`, `RSVD`, or `ECO_SPARE`. These should be preserved as generated because reserved/spare fields may still be part of the hardware ABI or used by bring-up/debug code.
- This requested range is not a syntactically complete semantic unit. It starts after the first `PA_SC_ENHANCE_3` shift and ends before the rest of `WGS_COMPUTE_DISPATCH_INITIATOR`; chunk-local validation must account for those intentional boundary splits.
- Repeated per-instance and per-CU blocks are easy to corrupt by copy/paste. `SPI_RESOURCE_RESERVE_CU_0` through `_15` and `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` should stay structurally identical except for the CU index in the macro name.
- Wide full-register masks such as `*_BASE_MASK 0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned-style use by consumers. Treating these values as signed arithmetic values would be risky outside the established macro patterns.
- Registers with status/counter semantics should not be assumed writable merely because masks exist in this header; access direction is defined by hardware documentation and consumer code outside this chunk.

## Unresolved Cross-Chunk References

- `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT` and the `//PA_SC_ENHANCE_3` header are immediately before this chunk. The rest of the `PA_SC_ENHANCE_3` masks are visible here, but the register group is not wholly contained by the requested line range.
- `WGS_COMPUTE_DISPATCH_INITIATOR` continues after line 34997 with additional shift fields, including vector L1 invalidation, ping-pong/tunnel/restore, wave32, AMP shader, preemption, interleave, dispatch, trace queue ID, and the full set of masks. This chunk only sees the opening shifts.
- Absolute register addresses and base indices are unresolved here; they are in the matching GC 12.1.0 offset/base headers and generated SoC base tables.
- The runtime paths that read or write these fields are outside the chunk, including AMDGPU graphics setup, debug, context-save, shader memory, cache/TLB, TCP/TXA, and compute dispatch code.
- The source generator and authoritative hardware register database are not visible, so the reason for reserved gaps, spare fields, and block-specific field widths cannot be proven from this chunk alone.


### chunk_0f96c07dde02_0015 lines 34998-37642

# Chunk Research: chunk_0f96c07dde02_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 34998-37642

## Scope

This chunk is a generated AMD GC 12.1.0 shader/register shift-mask header segment. It contains only C preprocessor `#define` constants and register-boundary comments; it defines no executable code, functions, structs, enums, or storage.

The range starts near the beginning of the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` address block, immediately after the `WGS_COMPUTE_DISPATCH_INITIATOR` comment and after the first few shift definitions from that register. It continues through:

- WGS compute dispatch setup and shader program resource fields.
- WGS control, firmware/RS64, interrupt, context-save, local aperture, scratch, metadata, latency, and status fields.
- GL1/GL1X/GL1C/GL1XC arbitration, DRAM burst, credit, cache/UTCL, compression, and status fields.
- SE CAC and DIDT/EDC control, throttle, threshold, power-delta, and weight fields.
- Performance counter data registers for GE2, GRBMH, PA, SPI, PC, SQ, SQG, SX, TA, TD, TCP, GL1, CB, DB, RMI, UTCL1, and WGS blocks.
- Beginning of performance counter select registers, ending inside `PA_SU_PERFCOUNTER2_SELECT`.

The chunk has 2,118 `#define` lines in this range: 1,057 `__SHIFT` macros and 1,121 `_MASK` macros.

## APIs And Macro Surface

The public surface is macro-only. Most register fields appear as generated pairs:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed by AMDGPU register access helpers and generated tables to pack, update, or extract MMIO bitfields. The matching register addresses are not in this file; they are expected from sibling generated GC 12.1.0 address/offset headers.

Major visible macro groups:

- `WGS_COMPUTE_*`: compute dispatch dimensions, starts, thread counts, program address, dispatch packet/scratch address, program resources, VMID, resource limits, per-SE CU/thread-management masks, temporary ring size, restart coordinates, thread trace enablement, dispatch IDs, request control, DDID index, checksum, interleave, relaunch, wave restore address, prescaled dimensions, user SGPR data registers, dispatch tunnel/end/nowhere control.
- `WGS_*` control block fields: clock-gating sync, interrupt context/status, error/endian controls, generated base addresses, ME1 microcode address/data/checksum, suspend/context-save base/control/size fields, DDID base/control, RS64 program counter/vector/control/interrupt/pending/exception fields, local instruction/data/scratch apertures, data-cache/instruction-cache base/bounds/control fields, pipe priority, wait timers, firmware version, busy/stalled/status fields, scratch index/data, latency-stat select/data, timer/message, metadata base/control, and thread control.
- `GL1*` control fields: `GL1_ARB_CTRL`, `GL1X_ARB_CTRL`, DRAM burst mask/control, arbiter status, GL1A/GL1XA credits and client-free delays, GL1/GL1X fine-grain clock-gating override, GL1XA compression/override fields, GL1C/GL1XC control/status, UTCL0 control/status/retry, and GL1C/GL1XC secondary control fields.
- `SE_CAC_*` and `DIDT_*`: shader-engine current/activity counter controls, override values, window accumulation and clock-cycle fields, DIDT EDC throttle thresholds, stall patterns, status/overflow, rolling and average power deltas, stall performance counters, and per-client CAC weights for LDS/TCP/SQ/SP/SQC/CU/UTCL1/GL1C/SPI.
- `*_PERFCOUNTER*_LO/HI`: low/high counter data fields for geometry/SE, GRBMH, PA SU/SC/PH, SPI, PC, SQ/SQG, SX, TA, TD, TCP, GL1C/GL1XC/GL1A/GL1XA, CB, DB, RMI, UTCL1, and WGS performance counters. Most are full-width 32-bit data masks.
- `TCP_PERFCOUNTER_FILTER*` and `TCP_PERFCOUNTER_SET_DEFINE`: TCP perf counter filtering and select-set definition fields.
- `*_PERFCOUNTER*_SELECT` and `*_SELECT1`: beginning of event-select programming fields. The visible select registers encode event selectors (`PERF_SEL*`), counter modes (`CNTR_MODE`), and per-event perf modes (`PERF_MODE*`). The range covers GE2 select registers 0-3, GRBMH select 0-1, PA_SU select 0-1, and starts PA_SU select 2.

## Control Flow

There is no runtime control flow in this chunk. The effective behavior is indirect and occurs in code that includes this header and uses the constants for MMIO register programming.

The field names imply several hardware programming flows:

- Compute dispatch setup: consumers program program-address, dispatch-packet, scratch, dimensions, starts, thread counts, resource limits, user data, and `WGS_COMPUTE_DISPATCH_INITIATOR` bits before launching WGS compute work.
- Relaunch/restart handling: restart coordinates, wave restore addresses, relaunch controls, dispatch tunnel/end, and dispatch IDs are likely used by queue recovery, preemption restore, or hardware scheduling paths.
- WGS firmware/control flow: RS64 control, program counter, interrupt, timer, local aperture, context-save, and scratch-index/data registers expose a microcontroller-style programming/debug interface.
- Cache/interconnect setup: GL1/GL1X arbitration, burst, status, credits, compression, and GL1C/GL1XC/UTCL fields tune or report shader-engine cache/interconnect behavior.
- Power/thermal/activity handling: CAC and DIDT EDC fields configure measurement windows, throttle thresholds, stall patterns, activity weights, and power-delta reporting.
- Performance monitoring: counter select registers choose events/modes, while LO/HI registers expose sampled counter values; filter registers narrow TCP counter attribution.

## State Represented

This chunk represents hardware state as bit positions and masks:

- Dispatch state: launch enable, partial TG, order/append modes, cache invalidate controls, ping-pong/tunnel/restore flags, wave32/AMP shader controls, thread dimensions, TG/thread counts, CU destinations, per-SE static thread masks, start/restart/prescaled dimensions, and user data payloads.
- Shader program resources: VGPR/SGPR counts, priority, float mode, privilege/debug/perf disable bits, LDS size, exception enables, TGID/TID controls, dynamic VGPR, WGP mode/takeover, forward progress, image-op, workgroup-round-robin, and scratch enablement.
- Addressing and aperture state: program, dispatch packet, scratch, restore, context-save, generated base, DDID base, IC/DC base/bounds, local data/instruction/scratch aperture base/mask fields, and metadata base/control.
- Interrupt and firmware state: interrupt context IDs, interrupt status/free-count, WGS error, RS64 interrupt/pending/exception, microcode load/checksum/version, timers, machine/vector registers, and scratch data.
- Cache and arbitration state: GL1/GL1X arbitration weights/status, DRAM burst limits, credit pools, client free delays, GL1C/GL1XC state, UTCL retry/status, and compression override controls.
- Activity, power, and throttling state: CAC soft/override/window fields, DIDT EDC throttle/threshold/stretch/counter/stall fields, rolling/average power delta, and per-block activity weights.
- Performance state: event selectors and modes, full-width counter data registers, filter enables, and TCP/GL1/PA/SQ/SPI/CB/DB/RMI/UTCL/WGS performance samples.

## Dependencies

The chunk depends on the broader generated AMDGPU register ecosystem:

- Matching GC 12.1.0 register address/offset definitions for these same register names.
- Register access helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Hardware-specific consumers in AMDGPU GC/KFD/PM/perf/debug paths that understand access permissions, sequencing, reset values, and read-clear/write-one-to-clear semantics.
- Adjacent generated chunks for complete register definitions where this chunk starts or ends mid-register.

There are no C include dependencies visible within this range because the file segment is pure macro data.

## Risks

- The range starts after the `WGS_COMPUTE_DISPATCH_INITIATOR` comment and misses its first shift definitions (`COMPUTE_SHADER_EN` through `SCALAR_L1_INV_VOL`). The visible range still contains later shifts and all visible masks, so the register definition is split across chunks.
- The range ends in the middle of `PA_SU_PERFCOUNTER2_SELECT`; the visible portion contains its shifts and masks but not the following `PA_SU_PERFCOUNTER2_SELECT1` and later select registers.
- Generated shift/mask headers compile even if a field value is wrong. Consumers would only fail at runtime through incorrect hardware programming, invalid counter readings, or unstable dispatch/cache/power behavior.
- Many fields represent status, pending, interrupt, or error bits. This header does not encode whether they are read-only, write-one-to-clear, self-clearing, sticky, privilege-gated, or safe to modify during active workloads.
- Address and instance pairing is external. A correct mask used with the wrong offset, SE/XCC instance, or address block can silently target unrelated hardware state.
- Several register families are mechanically repeated (`*_PERFCOUNTER*`, `SE_CAC_WEIGHT_*`, `WGS_GP*`, `WGS_DATA*`, per-SE static thread management). Repetition increases the chance of generator or merge mistakes that are visually hard to spot.
- Some hardware control fields are high impact: dispatch initiator, program resource, cache arbitration, compression override, CAC/DIDT throttling, and firmware/RS64 controls can affect correctness, performance, or hangs if programmed out of sequence.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the full beginning of `WGS_COMPUTE_DISPATCH_INITIATOR`, including the register comment and initial shift definitions before line 34998.
- Previous chunk: needed to understand the preceding `SPI_TCP_CNTL` block that ends immediately before this WGS compute address block.
- Next chunk: needed to complete the PA_SU performance select family after `PA_SU_PERFCOUNTER2_SELECT`, including `PA_SU_PERFCOUNTER2_SELECT1`, PA_SU counter 3 select registers, and likely later PA/other performance selector definitions.
- External address headers: needed to map these shift/mask macros to concrete MMIO addresses and instance scopes for `CHIP_XCD_gfxip_xcc_gfx_se_*` address blocks.
- External driver consumers: needed to determine exact semantics for WGS dispatch/relaunch/tunnel controls, RS64 firmware registers, interrupt clearing, CAC/DIDT throttle programming, and performance counter sampling/filtering.


### chunk_b9ae210e74fc_0016 lines 37643-40032

# Chunk Research: chunk_b9ae210e74fc_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 37643-40032

## Scope

This chunk is a generated slice of the GC 12.1.0 register shift/mask header. It contains only preprocessor constants for hardware register bitfields: 2,169 `#define` lines in this range, split into 1,084 `__SHIFT` symbols and 1,085 `_MASK` symbols. There are no functions, structs, enums, storage definitions, includes, or executable C statements in the chunk.

The line range starts in the middle of the `PA_SU_PERFCOUNTER2_SELECT` register definition, so the opening `__SHIFT` fields for that register live in the previous chunk while this chunk begins with its remaining masks. It ends at the start of `GFX_ICG_TCP_CTRL`, exposing only the first three `SOFT_OVERRIDE_*__SHIFT` definitions while the rest of that register's fields continue in the next chunk.

The visible register surface is mostly performance-monitor selection/control state for graphics blocks, shader thread trace configuration/status, and graphics clock-gating override controls under `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pwrdec`.

## APIs And Macro Surface

The public interface in this chunk is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field inside a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask, usually with an `L` suffix.
- Consumers are expected to combine these macros with matching register address macros from the GC 12.1.0 offset header and AMD's register helper macros.

Major visible API families:

- PA/SPI/PC/SQ/SQG/SX/TA/TD/TCP/GL1/CB/DB/RMI/PA_PH/UTCL1/WGS performance counters. These include repeated `*_PERFCOUNTER<N>_SELECT` and `*_SELECT1` layouts using fields such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, `SPM_MODE`, `COUNTER_MODE*`, and `PERF_MODE*`.
- `SPI_PERFCOUNTER_BINS`, which defines four min/max performance-counter bin windows: `BIN0_MIN/MAX` through `BIN3_MIN/MAX`.
- SQ and SQG performance-counter controls. `SQG_PERFCOUNTER_CTRL` and `SQ_PERFCOUNTER_CTRL` expose shader-stage enables (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`) and per-pipe disable bits. `SQG_PERFCOUNTER_CTRL2` and `SQ_PERFCOUNTER_CTRL2` expose `FORCE_EN` and `VMID_EN`, while `SQG_PERF_SAMPLE_FINISH` exposes a `STATUS` field.
- SQ thread trace registers. The chunk defines buffer size/base fields for two trace buffers, trace control fields, SIMD/WGP/SA/wave-type masks, token inclusion/exclusion masks, write pointer fields, halt/poweroff handshake fields, status/error/owner fields, draw/marker/drop counters, and finish-done debug fields.
- Filter and counter-control registers for CB/DB/RMI. `CB_PERFCOUNTER_FILTER` provides operation, format, clear, MRT, sample-count, and fragment-count filter selectors/enables. `RMI_PERF_COUNTER_CNTL` provides transaction/event/TC enable selection, window masks, CID/VMID filters, burst-length threshold, soft reset, and SPM selection.
- GL1 cache-family performance counters. `GL1C`, `GL1XC`, `GL1A`, and `GL1XA` each expose repeated performance counter select/select1 layouts.
- Graphics power/clock-gating controls in the pwrdec address block. These include `GFX_ICG_SPI_*`, `CGTX_SPI_DEBUG_CLK_CTRL`, `GFX_ICG_PC_CLK_CTRL`, `GFX_ICG_BCI_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_GS_NGG_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_CLK_CTRL`, `ICG_SQ_CLK_CTRL`, `ICG_SP_CLK_CTRL`, `GFX_ICG_SX_CLK_CTRL0` through `4`, `GFX_ICG_TA_CTRL`, `GFX_ICG_TD_CTRL`, `DB_CGTT_CLK_CTRL_0`, `GFX_ICG_CB_CTRL`, `GFX_ICG_RMI_CTRL`, `GFX_ICG_SE_CAC_CLK_CTRL`, and `CGTT_PH_CLK_CTRL0` through `3`.

## Control Flow

There is no software control flow in this header chunk. It contributes compile-time constants that become meaningful when driver code programs or decodes GC 12.1.0 MMIO registers.

The hardware-side flows implied by the field names include:

- Performance-counter setup: select events for multiple GPU blocks, select counter modes, select performance modes, optionally enable streaming/perf modes, apply VMID/CID/window filters, and restrict counters to shader stages or command processor pipes.
- Performance sampling and read synchronization: `POLL_BEFORE_PERF_READ`, `SQG_PERF_SAMPLE_FINISH__STATUS`, and force/VMID enable fields indicate that consumers may need to sequence counter selection, sampling, polling, and readback outside this header.
- SQ thread trace capture: program buffer base/size registers, choose trace modes and flush behavior, filter lanes/wave types/tokens/register events, observe write pointers and buffer-full/error status, and coordinate halt or poweroff restore handshakes.
- Clock-gating override programming: pwrdec control registers expose on-delay/off-hysteresis fields, clock-group override bits, per-subunit soft overrides, debug/perf enable bits, and global or register overrides for SPI, PC, BCI, VGT, GS/NGG, PA, SQ/SQG, SX, TA, TD, DB, CB, RMI, SE CAC, and PH clock domains.

Actual ordering, locking, register access, polling loops, and legal values are outside this chunk. This file only supplies the bit positions used by those flows.

## State And Data Effects

The chunk itself has no mutable software state and performs no I/O. Its constants describe hardware register state that external consumers may read or write.

State described by the visible macros includes:

- Performance-monitor selector state across many graphics pipeline blocks: event IDs, paired event selectors, counter modes, performance modes, SPM modes, counter filtering, VMID/CID filtering, and soft-reset bits.
- SQ and SQG perfmon enable state for shader stages and command processor pipe participation.
- SQ thread trace runtime state: buffer addresses/sizes, control mode, interrupt/flush/stall settings, lane and token filters, write pointer and buffer ID, CGCG/poweroff halt handshake, finish/error/busy/owner VMID status, buffer-full and issue status, and several 32-bit draw/marker/drop counters.
- Clock-gating and power-management override state in the pwrdec block: delay/hysteresis timing, group overrides, register/global overrides, soft stall overrides, debug/perf enables, forced WGP-on masks for shader ALU/TEX/LDS, and fine-grained functional clock overrides for SQ/SX/TA/TD/DB/CB/RMI/PH paths.

Several field names imply side-effect-sensitive writes even though the header does not encode access semantics: `PERF_SOFT_RESET`, `FORCE_EN`, `FORCE_WGP_ON_*`, `ENTER_CGCG`, `ENTER_POWEROFF`, `REG_OVERRIDE`, `SOFT_OVERRIDE*`, `DBG_ENABLE`, `PERF_ENABLE`, `POLL_BEFORE_PERF_READ`, and full-width override masks.

## Dependencies

- The matching offset/address definitions for these masks should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` or another generated GC 12.1.0 offset header. This chunk has fields but no register addresses.
- Runtime consumers depend on AMD register helper conventions that paste register and field names into `__SHIFT` and `_MASK` macro names. Macro spelling, capitalization, and double-underscore separators are part of the API.
- The semantic source of truth is AMD's generated ASIC register database or hardware documentation. This header gives bit positions and masks but not reset values, access permissions, enumerated field values, write-one-to-clear behavior, reserved-bit rules, or programming sequences.
- The chunk is tied to GC 12.1.0 graphics block naming. Similar register families exist in other ASIC generations, but reusing these symbols with a different generation's offset table would be unsafe.
- Performance-monitor consumers also depend on separate event ID definitions or documentation that map `PERF_SEL*` numeric values to hardware events. Those event tables are not visible in this chunk.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can silently program the wrong hardware bits while still compiling cleanly.
- Shift/mask pairing is deliberately split by chunk boundaries here: this range has one more mask than shift because it begins with the tail of `PA_SU_PERFCOUNTER2_SELECT`, and it ends with shift-only `GFX_ICG_TCP_CTRL` fields whose masks continue later. A whole-file merge must not treat the local count mismatch as a header error.
- Repeated performance-counter layouts are similar but not identical. Some blocks expose full `PERF_SEL/PERF_SEL1/CNTR_MODE/PERF_MODE*` fields, some expose only `PERF_SEL/PERF_MODE`, SQ/SQG use `SPM_MODE`, and UTCL1/WGS use `COUNTER_MODE*` or `CNTR_MODE*` naming. Consumers must use exact register-specific fields.
- Several masks use high bits such as `0x80000000L` or full-width masks such as `0xFFFFFFFFL`. Register helper code should preserve unsigned-width behavior and avoid signed-integer assumptions.
- Clock-gating override fields can disable normal power-management behavior or force clocks on. Incorrect writes can affect power, performance, debug visibility, or stability.
- Thread trace buffer and status fields are capture-path sensitive. Incorrect base/size/mode/mask values can cause lost packets, write errors, incomplete traces, or tracing the wrong VMID/SIMD/WGP subset.
- The generated spelling `DEPRICATED_RBIU_INPUT_OVERRIDE` appears in `CGTT_VGT_CLK_CTRL`; even if misspelled semantically, the macro token is part of the generated ABI and should not be corrected locally without regenerating all dependent headers/consumers.
- `RESERVED` fields are present in several clock-control registers. Their masks document bit coverage but do not imply that arbitrary writes to reserved bits are safe.

## Unresolved Cross-Chunk References

- Lines before 37643 contain the beginning of `PA_SU_PERFCOUNTER2_SELECT`, including its `__SHIFT` definitions and possibly prior PA SU performance-counter registers. This chunk starts with only the remaining masks for that register.
- Lines after 40032 continue `GFX_ICG_TCP_CTRL`, starting with `SOFT_OVERRIDE_3__SHIFT` and later masks. The complete TCP clock-gating override register cannot be summarized from this chunk alone.
- The same source file is chunked into 18 parts. Neighboring chunk 15 covers lines 34998-37642, and chunk 17 covers lines 40033-42388 according to `Docs/researches/chunk_manifest.tsv`.
- Absolute register addresses, base indexes, and per-instance mapping must be resolved from the GC 12.1.0 offset/header tables outside this chunk.
- Runtime code that programs performance counters, SPM, SQ thread trace, RMI filters, or graphics clock-gating controls is not present here. Sequencing, synchronization, access type, reset defaults, legal event IDs, and reserved-bit requirements remain unresolved from this chunk alone.


### chunk_b3383735c729_0017 lines 40033-42388

# Chunk Research: chunk_b3383735c729_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

Line range: 40033-42388

## Scope and Role

This chunk is part of an auto-generated AMD GC 12.1.0 register shift/mask header. It exports preprocessor constants only: each register field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro. There are no C functions, types, storage definitions, inline helpers, or executable control flow in this range.

The visible register definitions cover several graphics core address blocks:

- The tail of the previous power/clock-gating area, beginning inside `GFX_ICG_TCP_CTRL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_sc_pwrdec`, with scan-converter clock gating controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1_pwrdec`, with GL1 clock and MGCG override controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_hypdec`, with GL1 pipe steering, shader-array/user, RMI redundancy, and shader-rate fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmh_hypdec`, with WGP/RB remap controls.
- `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_gcvmsharedpfdec`, `gcvml2pfdec`, and `gcl2tlbpfdec`, with GC VM shared, L2, page-fault, TLB, credit, and translation-assist fields.
- `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_gcvmsharedvcdec` and `gcvml2vcdec`, with framebuffer/system aperture, per-context VM controls, context-disable controls, and invalidation semaphore/request fields.

## API Surface

The public API is the macro namespace included by AMDGPU driver code that reads or writes memory-mapped GC registers. The macros are intended to be paired with register-address macros from neighboring generated headers, typically by callers using read-modify-write helpers or bitfield construction helpers.

Important macro families in this chunk include:

- Clock-gating and power gating controls:
  - `GFX_ICG_TCP_CTRL`, `GFX_ICG_TCP_CTRL2`, `ICG_LDS_CLK_CTRL`, `GFX_ICG_UTCL1_CTRL`, `GFX_ICG_GRBMH_CTRL`.
  - `CGTT_SC_CLK_CTRL0` through `CGTT_SC_CLK_CTRL4`.
  - `ICG_GL1C_CLK_CTRL`, `ICG_GL1XC_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_GL1XA_CTRL`.
  - `GL1I_GL1R_MGCG_OVERRIDE` and `GL1XI_GL1XR_MGCG_OVERRIDE`.
- GL1 and shader-array topology controls:
  - `GL1_PIPE_STEER_LSB`, `GL1_PIPE_STEER_MSB`, and `GL1_HASH_CFG`.
  - `GC_USER_SHADER_ARRAY_CONFIG`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, and `GC_USER_SHADER_RATE_CONFIG_1`.
- GRBMH remapping:
  - `GRBMH_WGP_SA0_REMAP_CNTL`, `GRBMH_WGP_SA1_REMAP_CNTL`.
  - `GRBMH_RB_SA0_REMAP_CNTL`, `GRBMH_RB_SA1_REMAP_CNTL`.
- GC VM shared and L2 control/status:
  - `GCMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_*`, `GCMC_SHARED_ACTIVE_FCN_ID`, `GCUTCL2_ICG_CTRL`, `GCUTCL2_CGTT_BUSY_CTRL`, and `GCUTCL2_GROUP_RET_FAULT_STATUS`.
  - `GCVM_L2_CNTL`, `GCVM_L2_CNTL2`, `GCVM_L2_CNTL3`, `GCVM_L2_CNTL4`, `GCVM_L2_CNTL5`, `GCVM_L2_STATUS`, `GCVM_L2_ICG_CTRL`, and `GCVM_L2_GCR_CNTL`.
  - `GCVM_L2_MM_GROUP_RT_CLASSES`, bank-select reserved-client fields, cache-parity controls, PTE cache dump controls, and walker throttle controls.
- Fault and debug fields:
  - `GCVM_DUMMY_PAGE_FAULT_*`.
  - `GCVM_L2_PROTECTION_FAULT_CNTL_*`, `GCVM_L2_PROTECTION_FAULT_STATUS_*`, `GCVM_L2_PROTECTION_FAULT_ADDR_*`, and default fault-address fields.
  - `GCVM_DEBUG`, `GCVML2_MAIN_DEBUG`, and `GCVML2_WALKER_DEBUG`.
- GPUVA VMID translation assist:
  - `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_ADDR_*`, `REQUEST_ATTR`, `RESPONSE_ADDR_*`, and `RESPONSE_ATTR`.
- Credit safety and interrupt-related controls:
  - `GCUTCL2_CREDIT_SAFETY_*`, `GCVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, `GCVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`, `GCVM_L2_UTCL2_FED_*`, and `GCVML2_IH_FAULT_INTERRUPT_CNTL`.
- TLB controls:
  - `GC_L2TLB_TLB0_STATUS` and `GC_L2TLB_TLB0_RETRY_CNTL`.
- VM aperture and context controls:
  - `GCMC_VM_FB_LOCATION_*`, `GCMC_VM_AGP_*`, `GCMC_VM_SYSTEM_APERTURE_*`, and `GCMC_VM_MX_L1_TLB_CNTL`.
  - `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, each with the same field layout for context enablement, page-table depth/block size, retry policy, and per-fault interrupt/default behavior.
  - `GCVM_CONTEXTS_DISABLE`, covering per-context disable bits and preserve flags.
- VM invalidation controls:
  - `GCVM_INVALIDATE_ENG0_SEM` through `GCVM_INVALIDATE_ENG17_SEM`.
  - `GCVM_INVALIDATE_ENG0_REQ` through the visible part of `GCVM_INVALIDATE_ENG12_REQ`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is declarative: address-block comments group related register field constants, and each register comment is followed by its field shifts and masks.

Consumer control flow exists outside this file. Typical users will select a register address from a sibling `*_d.h` or offset header, then use these constants to compose a register value or extract fields. For example, GC VM initialization paths may use `GCVM_CONTEXT*_CNTL` masks to enable VM contexts and set fault behavior, while TLB invalidation paths may use `GCVM_INVALIDATE_ENG*_REQ` and `GCVM_INVALIDATE_ENG*_SEM` fields as part of a request/acknowledgement sequence.

## State Represented

Although the file itself holds no state, the constants describe hardware state in several sensitive areas:

- Clock-gating override state for texture cache, LDS, UTCL1, GRBMH, scan converter, and GL1 blocks. Setting override bits can force clocks on/off or alter dynamic/static clock behavior, affecting power and liveness.
- GL1 pipe steering and hash state, which can influence how work, channels, or cache traffic is distributed.
- Harvesting, remap, and redundancy state for WGPs, shader arrays, render backends, and RMI lanes. These fields likely reflect SKU configuration, repaired units, or topology remapping.
- GC VM aperture state for framebuffer, AGP, and system address ranges.
- Per-VM-context translation state for contexts 0-15, including page-table depth, block size, context enablement, retry policy, and fault handling.
- GCVM L2 cache/TLB state, including cache controls, bank selection, parity checking/injection, GCR client settings, PTE dump controls, walker throttling, and outstanding/credit-safety settings.
- Fault capture and reporting state, including dummy-page faults, protection-fault status, faulting addresses, default physical addresses, VMID/VFID/client IDs, and poison/fault interrupt controls.
- VM invalidation request/semaphore state across multiple invalidation engines.

## Dependencies and Integration Points

This header depends only on the C preprocessor. It is meant to be included by other AMDGPU sources, not compiled independently.

External integration points are implicit:

- Register address definitions for the same ASIC/register block live outside this chunk, likely in sibling generated address headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`.
- AMDGPU register helpers such as read/write, field-update, and mask/shift helpers consume these macros. This chunk does not define those helpers.
- Firmware, bring-up scripts, and driver code must agree with the hardware register specification that generated this file. The values here are contract data, not computed behavior.
- The repeated VM-context and invalidate-engine layouts imply external loops or tables may index contexts/engines elsewhere, but this header only exposes flattened macro names.

## Risks and Edge Cases

- The chunk starts in the middle of `GFX_ICG_TCP_CTRL`; `SOFT_OVERRIDE_0` through at least `SOFT_OVERRIDE_2` shifts and the register comment are outside this line range. The visible `GFX_ICG_TCP_CTRL` macro set is incomplete unless merged with the previous chunk.
- The chunk ends in the middle of `GCVM_INVALIDATE_ENG12_REQ`; several mask definitions for that register and later invalidate request engines are outside this range. The visible `GCVM_INVALIDATE_ENG12_REQ` macro set is incomplete unless merged with the next chunk.
- Since this is generated hardware contract data, a one-bit shift or mask error can silently corrupt register programming. Risk is highest around multi-bit fields such as VMID/VFID/client IDs, page-table depth, remap targets, address high bits, and invalidate request masks.
- Many register families are repetitive. Manual edits are error-prone because a copy/paste mismatch between a field name, shift, and mask may compile cleanly but program the wrong hardware bit.
- Several fields are control/status handshake fields (`READY`, `REQ`, `ACK`, invalidate semaphores, status bits). Callers must know which bits are write-one, read-only, sticky, or self-clearing from the hardware spec; this header does not encode access semantics.
- Address fields are split into low/high registers with different widths, such as 32-bit low parts and 8- or 13-bit high parts. Consumers must combine them with the correct page/address granularity.
- Per-context fault-policy macros are duplicated for contexts 0-15. Code that updates a single context by string-like macro selection cannot derive the macro names dynamically in C; it needs explicit switch/table logic or generated call sites.
- The `GCVM_INVALIDATE_ENG*_REQ` macros repeat the same layout across engines, but this chunk only reaches engine 12. Whole-file analysis is needed to confirm the count and whether engines 13-17 also have request registers matching the semaphore count.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of the `GFX_ICG_TCP_CTRL` register definition and the preceding `CGTT_PH_CLK_CTRL3` family. Merge must reconstruct the full `GFX_ICG_TCP_CTRL` shift/mask set.
- Next chunk: should continue `GCVM_INVALIDATE_ENG12_REQ` and likely define additional `GCVM_INVALIDATE_ENG13_REQ` through higher engines plus subsequent register blocks. Merge must verify invalidation engine request coverage against the semaphore definitions visible here.
- Whole-file context is needed to identify include guards, generated-header provenance comments, and any naming aliases or duplicated fields outside this chunk.
- Consumer code is outside this chunk; the report cannot confirm which of these macros are actively used by AMDGPU initialization, fault handling, VM invalidation, power management, or debug paths.


### chunk_bdbd6a06a61a_0018 lines 42389-44638

# Chunk Research: chunk_bdbd6a06a61a_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`  
Line range: 42389-44638

## Scope And Shape

This chunk is the final 2,250 lines of `gc_12_1_0_sh_mask.h`, a generated AMD GPU GC 12.1.0 register field mask header. It contains only C preprocessor constants: approximately 1,851 `#define` entries, split almost evenly between `__SHIFT` and `_MASK` field definitions, followed by the file-closing `#endif` on line 44638.

The exposed "API" is macro-level rather than function-level. Consumers include this header to construct, mask, decode, or compare hardware register bitfields for GCVM, UTCL2/L2TLB/ATC L2, performance counters, and shader queue wave debug state. There are no functions, structs, enums, inline helpers, includes, or direct side effects in this chunk.

## Macro API Surface

The chunk begins in the middle of `GCVM_INVALIDATE_ENG12_REQ` and then defines complete repeated families for:

- `GCVM_INVALIDATE_ENG13_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: invalidation request fields such as per-VMID request bits, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault clearing, logging, 4K-only invalidation, and PDE3 invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: acknowledgement and semaphore fields for invalidation engines.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high address range fields associated with invalidation engines.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*`: low/high base, start, and end address field macros for per-context page tables.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `GCVM_L2_CONTEXT0...15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: shared and per-context L2 PTE cache fragment sizing and bank-select fields.
- Multiple address blocks for `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_*`, covering VF, PR, PL, HV, PSP, ATC L2, and L2TLB decode spaces.
- `GCMC_VM_L2_PERFCOUNTER*`, `GCUTCL2_PERFCOUNTER*`, `GC_ATC_L2_PERFCOUNTER*`, and `GC_L2TLB_PERFCOUNTER*`: performance counter result/config/control fields.
- `GCVM_PCIE_ATS_CNTL`, `GCMC_VM_NB_*`, XGMI/GPUIOV, cacheable/local/LPDDR/FB aperture fields, IOMMU and translation-bypass fields, and virtual reset controls.
- `GC_ATC_L2_*`: ATC L2 control, cache data, status, clock gating, port control, bank masks, fault control/status/address fields.
- `GC_L2TLB_*`: TMZ, credit safety, MTYPE encoding, compression enable, retry-timeout status, reserved-space encoding status, and ECC/parity injection controls.
- `SQ_*`: shader queue local debug status/control, wave mode/status/state, register/LDS allocation, instruction-buffer status, performance snapshot data, exception/trap flags, scratch/PC/TTMP/M0/EXEC registers, hardware IDs, scheduling mode, DVGPR allocation, and XNACK state/mask fields.

Each register field typically has a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted 32-bit mask, usually with an `L` suffix.

This convention is the main contract. Downstream code is expected to combine these with register read/write helpers from other AMDGPU headers rather than call anything from this file.

## Control Flow

There is no executable control flow. The only ordering is declaration order, which mirrors hardware register blocks and repeated register instances. Important structural transitions visible in this chunk are:

- The chunk starts after the first part of `GCVM_INVALIDATE_ENG12_REQ`, so the `PER_VMID_INVALIDATE_REQ` and `FLUSH_TYPE` shift fields for engine 12 are outside this line range while the rest of engine 12's shifts and masks are inside it.
- Invalidation request macros are followed by invalidation acknowledgement macros, address range macros, context page-table address macros, cache fragment size macros, then several hardware address blocks.
- The final major transition is from GCVM/UTCL2/L2TLB/ATC L2 register fields into `gfx_se_sqind` shader queue indexed register fields.
- The file ends in this chunk with `#endif`, so the header guard or conditional opening is outside this chunk.

## State Modeled

The state represented is hardware register state, not C storage state.

The GCVM invalidation families model TLB/cache invalidation requests and acknowledgements per engine and per VMID. Request fields can target L2 PTEs, multiple L2 PDE levels, L1 PTEs, fault status clearing, request logging, and 4K-only invalidation. Acknowledgement fields expose per-VMID acknowledgement bits and a semaphore bit.

The GCVM context page-table families model low/high halves of page-table base, start, and end addresses for contexts 0 through 15. These macros are likely paired with register offset definitions in neighboring `*_offset.h` or `*_d.h` files.

The L2/ATC/L2TLB sections model memory translation, caching, apertures, and fault handling state:

- PTE cache fragment sizing and bank selection.
- PCIe atomic and ATS/ATC enablement.
- L2/ATC/L2TLB performance counter selection, mode, enable, clear, trigger, and result fields.
- NB MMIO base/limit, PCI control/arbitration, top-of-DRAM, XGMI LFB, GPUIOV enable, FB and system-memory aperture boundaries.
- IOMMU enablement, GPU-host translation, translation assist, bypass-by-VMID, default page-on-fault fields, and compression override controls.
- ATC L2 cache data visibility, fault status, fault address capture, cache invalidation mode, clock gating, SDP port controls, and bank selection.
- L2TLB retry-timeout and reserved-space-encoding diagnostic state, including VMID, VF/VFID, permission bits, TMZ, client ID, TLB ID, clear bits, and PCIe atomic indicators.

The `SQ_*` section models shader wave/debug state:

- Busy and wave slot status.
- Wave execution mode, wave status, privileged state, GPR/LDS/DVGPR allocation, instruction-buffer counters, XNACK state, hardware identity, scheduling, scratch base, PC, TTMP registers, M0, and EXEC masks.
- Exception and trap fields split between privileged exception flags, user exception flags, and trap controls.
- Performance snapshot fields for issue state, no-issue reasons, wave IDs, counters, arbitration issued/stalled flags, and sampled PC.

## Dependencies And Integration

This header depends on AMDGPU's generated register definition ecosystem for meaning and use:

- Register address/offset macros are expected to live in companion generated headers, not in this chunk.
- Register read/write/update helpers are external to this header. These masks are raw constants used by those helpers.
- The numeric field layout depends on the GC 12.1.0 hardware register specification and generated ASIC register database.
- Naming conventions must remain aligned with other AMDGPU headers. Code commonly constructs values by shifting a field value by `__SHIFT` and masking with `_MASK`.

There are no direct include dependencies visible in the chunk body, but the closing `#endif` confirms this is part of a guarded header whose opening guard appears earlier in the file.

## Risks And Edge Cases

- The chunk begins mid-register family. Any standalone analysis of `GCVM_INVALIDATE_ENG12_REQ` from this chunk alone is incomplete because its early fields are in the previous chunk.
- The macros are generated and highly repetitive. Manual edits risk subtle field drift across repeated engine/context/perf-counter instances.
- Many masks occupy high bits, including bit 31 fields such as enable/clear/status indicators. Consumers should use unsigned or appropriately wide arithmetic when composing values to avoid signedness surprises from `L`-suffixed constants.
- Several register families encode control and clear bits next to status fields, such as fault clearing, retry-timeout clearing, performance counter clearing, and virtual reset controls. Incorrect use can acknowledge or clear hardware state rather than only observe it.
- Address fields are split across low/high registers and often use partial masks such as 25-bit, 28-bit, or 20-bit ranges. Consumers must combine these with the companion register offsets and hardware address granularity rules from outside this chunk.
- Debug and wave-state fields expose privileged execution, trap, fault, XNACK, and shader scheduling state. Mis-decoding these fields can affect diagnostics, hang analysis, and fault reporting.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG12_REQ` starts before line 42389. The full field set and section comment for engine 12 must be read from the preceding chunk.
- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG11_REQ` are outside this chunk and are needed to confirm whether all invalidate request engines use the same bit layout.
- The header guard, SPDX/license material, generated-file provenance, include context, and any earlier address block markers are outside this chunk.
- Register offset definitions and enum/value definitions for field contents are not present here; they must be resolved from companion AMD GC 12.1.0 register headers and driver call sites.
- Because this chunk ends the file, no later chunk can add more macros, but the final per-file report must merge this tail with earlier chunks to describe the full header consistently.

