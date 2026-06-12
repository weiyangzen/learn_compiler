# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_97820fe5b241_0001: lines 1-2530
- chunk_0a0a3034af9d_0002: lines 2531-3300

## Synthesized Findings

### chunk_97820fe5b241_0001 lines 1-2530

# Chunk Research: chunk_97820fe5b241_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`  
Line range: 1-2530

## Scope And Role

This chunk is the first 2,530 lines of the generated AMD SDMA 4.4.2 shift/mask header. It contains the MIT-style license, include guard `_sdma_4_4_2_SH_MASK_HEADER`, and 2,138 `#define` constants describing bit positions and masks for SDMA MMIO register fields in the `aid_sdma_insts_sdma0_sdmadec` address block.

The file does not define executable C functions or data objects. Its API surface is preprocessor symbols consumed by SDMA driver code through field helper macros such as `REG_SET_FIELD()` and direct bit tests. The adjacent `sdma_4_4_2_offset.h` header supplies register addresses; this header supplies the per-register field layout.

The requested range ends inside the `SDMA_RLC4_*` register family, after the `SDMA_RLC4_RB_CNTL` field masks and before the rest of the RLC4 queue register field definitions.

## Macro API Surface

The public interface in this chunk is a set of macro pairs using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups covered in this chunk:

- Global SDMA microcode and control registers: `SDMA_UCODE_ADDR`, `SDMA_UCODE_DATA`, `SDMA_F32_CNTL`, `SDMA_PROGRAM`, `SDMA_STATUS_REG`, `SDMA_STATUS1_REG`, `SDMA_STATUS2_REG`, `SDMA_STATUS3_REG`, `SDMA_STATUS4_REG`, `SDMA_CNTL`, `SDMA_POWER_CNTL`, `SDMA_CLK_CTRL`, `SDMA_FREEZE`, `SDMA_POWER_GATING`, `SDMA_PGFSM_*`, and related clock/power/status controls.
- Virtualization and VM registers: `SDMA_MMHUB_CNTL`, `SDMA_MMHUB_TRUSTLVL`, `SDMA_VM_CNTL`, `SDMA_VM_CTX_LO`, `SDMA_VM_CTX_HI`, `SDMA_ACTIVE_FCN_ID`, `SDMA_VM_CTX_CNTL`, `SDMA_VIRT_RESET_REQ`, `SDMA_VF_ENABLE`, and GPU IOV violation logs.
- Register classification bitmaps: `SDMA_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA_PUB_REG_TYPE0` through `TYPE3`, which expose one-bit membership flags for context/public register save/restore groups.
- Error detection, RAS, EDC, and error log registers: `CC_SDMA_EDC_CONFIG`, `SDMA_EDC_COUNTER`, `SDMA_EDC_COUNTER2`, `SDMA_RAS_STATUS`, `SDMA_UE_ERR_STATUS_LO`, `SDMA_UE_ERR_STATUS_HI`, `SDMA_ERROR_LOG`, and related address/data registers.
- UTCL1 translation/cache controls and status: `SDMA_UTCL1_CNTL`, watermarks, read/write status banks, invalidation/XNACK registers, timeout, and page controls.
- Performance counter registers: `SDMA_PERFCNT_PERFCOUNTER0_CFG`, `SDMA_PERFCNT_PERFCOUNTER1_CFG`, result control, miscellaneous control, and low/high counter result fields.
- Addressing and configuration registers: `SDMA_GB_ADDR_CONFIG`, `SDMA_GB_ADDR_CONFIG_READ`, `SDMA_PHYSICAL_ADDR_LO`, `SDMA_PHYSICAL_ADDR_HI`, HBM page config, burst controls, and SDMA ID/version fields.
- Ring/context queue families for `SDMA_GFX_*`, `SDMA_PAGE_*`, and `SDMA_RLC0_*` through `SDMA_RLC3_*`, plus the beginning of `SDMA_RLC4_*`.

The ring/context queue families repeat a common field layout for:

- Ring buffer control, base, read pointer, write pointer, and write-pointer polling registers.
- Indirect buffer control, read pointer, offset, base, and size registers.
- Skip count, context status, doorbell, doorbell log, watermark, CSA address, preempt, dummy, AQL, minor pointer update, mid-command data, and mid-command control registers.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled only by the preprocessor include guard.

Runtime behavior emerges in consumers. For example, `amdgpu/sdma_v4_4_2.c` reads and writes SDMA registers such as `regSDMA_GFX_RB_CNTL`, then uses these macros through `REG_SET_FIELD()` to set fields including `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `IB_ENABLE`, `DOORBELL.ENABLE`, `DOORBELL_OFFSET.OFFSET`, and `UTC_L1_ENABLE`. `amdgpu_amdkfd_gc_9_4_3.c` uses the RLC queue masks directly when loading KFD SDMA MQDs, including disabling `SDMA_RLC0_RB_CNTL__RB_ENABLE_MASK` and polling `SDMA_RLC0_CONTEXT_STATUS__IDLE_MASK`.

## State And Data Semantics

The chunk encodes hardware register state, not software-owned state. Important state categories visible here include:

- Engine control state: halt, step, reset, auto context switch, soft reset, SEM wait, freeze, idle detection, clock gating, power gating, and firmware control bits.
- Queue state: ring enablement, ring size, ring base addresses, read/write pointers, writeback and polling addresses, doorbell enable/capture state, queue VMID/privilege, indirect buffer state, AQL packet sizing, and minor pointer update enablement.
- Context-switch state: context selected/idle/expired/exception flags, context switch readiness, preempted/preempt disable flags, CSA address fields, mid-command split/copy/preempt state, and register type bitmaps used for context save/restore classification.
- VM and virtualization state: active VF ID, PF/VF reset requests, VF enablement, VM context address/control fields, MMHUB unit/trust level fields, and GPU IOV violation logs.
- Translation/cache state: UTCL1 redirection, ordering, client ID, invalidation, XNACK, timeout, page, and read/write outstanding status fields.
- Diagnostics and reliability state: status registers, EDC counters, UE error status, RAS status, error log fields, performance counter selection/result fields, and miscellaneous dummy/scratch registers.

Most address fields expose alignment constraints through nonzero shifts and low-bit-cleared masks, such as `ADDR` fields starting at bit 2 or bit 5. Full-width data/pointer fields generally use `0xFFFFFFFFL`, while high address fields may be narrower, such as 24-bit high base addresses.

## Dependencies

Direct consumers must include this header together with `sdma_4_4_2_offset.h`, because the offset header defines symbols such as `regSDMA_GFX_RB_CNTL` while this header defines symbols such as `SDMA_GFX_RB_CNTL__RB_ENABLE_MASK` and `SDMA_GFX_RB_CNTL__RB_ENABLE__SHIFT`.

Known local consumers visible from this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c`, which programs SDMA firmware, rings, page queues, doorbells, context switching, power/control registers, and debug register lists.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, which programs and inspects SDMA RLC queue registers for KFD/HQD SDMA queue management.

The macros rely on AMDGPU/SOC15 register helper conventions, especially generated register names, instance-aware accessors such as `RREG32_SDMA()`/`WREG32_SDMA()`, SOC15 offset calculations, and bitfield helper macros that concatenate register and field names.

## Risks And Maintenance Notes

This is generated hardware contract data. Manual edits are high risk because a single wrong shift or mask silently corrupts MMIO programming and may break ring setup, queue scheduling, VM fault handling, reset, power management, or diagnostics.

Many queue families intentionally duplicate the same field names across `GFX`, `PAGE`, and `RLCn` prefixes. Consumers depend on the exact prefix matching the register being programmed. Accidentally using a mask from a different family may compile if the field names are similar, but it documents the wrong hardware block and may become incorrect if future ASIC definitions diverge.

Masks use the `L` suffix and are intended for 32-bit register fields. Callers should keep the usual unsigned 32-bit MMIO typing discipline to avoid sign-extension or width surprises when composing wider address values.

Several fields encode alignment by excluding low bits. Consumers that write raw register values instead of using helper macros must preserve those alignment requirements, for example doorbell offsets and ring pointer writeback addresses with masks ending in `...FFFC`, and IB base low addresses with masks ending in `...FFE0`.

Register type bitmap macros have broad `RESERVED` masks. Driver code should avoid treating reserved bits as writable feature flags unless validated against the hardware specification or generated source.

Because this header is paired with offset headers and packet/firmware logic, validating it in isolation is limited. Build-time success only proves symbols exist; behavioral validation requires hardware-facing SDMA initialization, reset, queue, and KFD queue-load paths.

## Unresolved Cross-Chunk References

The full header continues after line 2530. The immediate continuation completes `SDMA_RLC4_*` definitions starting with `SDMA_RLC4_RB_BASE`, `RB_RPTR`, write-pointer polling, IB, context status, doorbell, status, watermark, CSA, AQL, minor pointer update, and mid-command fields.

Later lines also define additional RLC queue families beyond the partial `RLC4` section visible here. The merged per-file report should describe the complete number of RLC queue families only after reviewing the remainder of the file.

The include guard opened in this chunk is not closed by line 2530; the closing `#endif` is outside the requested range.

The precise generation source for this header is not visible in this chunk. Any cross-check of mask correctness must consult the ASIC register generator inputs or AMD hardware specification, not just nearby C consumers.


### chunk_0a0a3034af9d_0002 lines 2531-3300

# Chunk Research: chunk_0a0a3034af9d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`  
Line range: 2531-3300

## Scope

This chunk is the final slice of a generated AMD SDMA 4.4.2 shift/mask header. It contains C preprocessor constants and register grouping comments only: 593 `#define` lines in the requested range, split into 296 `__SHIFT` constants and 297 `_MASK` constants, plus the closing `#endif` at line 3300. There are no functions, structs, enums, executable statements, storage objects, direct MMIO accesses, loops, branches, locks, or local include directives.

The range starts in the middle of `SDMA_RLC4_RB_CNTL`: only the final `SDMA_RLC4_RB_CNTL__RB_VMID_MASK` definition is visible at line 2531. It then finishes the rest of the `SDMA_RLC4` queue-context field metadata, defines complete repeated queue-context schemas for `SDMA_RLC5`, `SDMA_RLC6`, and `SDMA_RLC7`, and closes the header guard.

## Exported APIs and Macro Families

The exported API is the macro namespace. Driver code includes this header and uses the field constants with matching SDMA 4.4.2 register address macros from companion headers.

- `REGISTER__FIELD__SHIFT` macros define the low bit position of a hardware register field.
- `REGISTER__FIELD_MASK` macros define the already-positioned mask for that field.
- The visible register families are `SDMA_RLC4_*`, `SDMA_RLC5_*`, `SDMA_RLC6_*`, and `SDMA_RLC7_*`.
- `SDMA_RLC4_*` is partial at the start: the chunk has only the final `RB_CNTL` mask, then all subsequent visible RLC4 registers from `RB_BASE` through `MIDCMD_CNTL`.
- `SDMA_RLC5_*`, `SDMA_RLC6_*`, and `SDMA_RLC7_*` are complete within this range from each `RB_CNTL` comment through each `MIDCMD_CNTL` mask block.

Each complete RLC queue family exposes the same register-field pattern:

- Ring buffer control: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, read-pointer writeback enable/swap/timer, `RB_PRIV`, and `RB_VMID`.
- Ring buffer addresses and pointers: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, and `RB_WPTR_HI`.
- Write-pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Read-pointer writeback address: `RB_RPTR_ADDR_HI` and `RB_RPTR_ADDR_LO`, including `RPTR_WB_IDLE`.
- Indirect buffer controls: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue execution state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `IB_SUB_REMAIN`, `DUMMY_REG`, `MINOR_PTR_UPDATE`, and `RB_AQL_CNTL`.
- Host signaling and diagnostics: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Context-save and mid-command state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

## Control Flow and Programming Model

This chunk has no local control flow. The runtime programming model is implied by the register fields and is implemented by AMDGPU SDMA code outside this header:

1. Driver code selects one SDMA RLC queue instance, such as RLC5, RLC6, or RLC7.
2. Register helper macros or inline functions combine a companion register offset with these shift and mask constants.
3. Writers compose bitfields for queue setup, pointer polling, doorbells, AQL, preemption, or mid-command restore state.
4. Readers extract status fields such as idle, exception, context-switch readiness, write-pointer update state, doorbell capture, or watermark counters.

The repeated schema implies the normal queue lifecycle: configure ring base/size and VMID, configure read-pointer writeback and write-pointer polling, configure IB and AQL behavior, enable doorbell signaling, observe context status, and use preemption/mid-command fields when context switching or recovering in-flight SDMA work. The header does not encode ordering, required waits, timeout policy, reset sequencing, interrupt handling, or locking.

## State Represented

The macros describe hardware register layout, not software-owned state. The visible hardware state categories include:

- Queue ring state: base address, high address bits, read/write pointers, ring size, swapping, privilege, VMID, and read-pointer writeback cadence.
- Host queue update state: doorbell enable/captured flags, doorbell offset, write-pointer poll address/control, write-pointer update pending/fail count, and doorbell log data.
- Indirect buffer state: enable/swap, switch-inside-IB behavior, command VMID, IB privilege, base address, read pointer, offset, size, and remaining sub-IB size.
- Context switch and preemption state: selected, idle, expired, exception, context-switchable, context-switch-ready, preempted, preempt-disable, and IB preempt request bits.
- Memory/address state: context-save-area low/high addresses, write-pointer poll address, read-pointer writeback address, and alignment-masked address fields.
- Flow-control and packet state: skip count, AQL enable/packet size/packet step, minor pointer update enable, and mid-command data/control registers used for command splitting or preemption restore.
- Watermark and outstanding work state: read and write outstanding counters exposed through `WATERMARK`.

Full 32-bit masks such as `0xFFFFFFFFL` are used for many pointer/data registers. Address-low masks such as `0xFFFFFFFCL` and `0xFFFFFFE0L` show that low address bits are reserved for alignment or status and must not be populated as address payload by consumers.

## Dependencies and Consumers

This chunk depends on the surrounding generated header for the opening include guard, provenance, and earlier SDMA field definitions. The `#endif` at line 3300 closes that guard, but the corresponding `#ifndef`/`#define` is outside this range.

The field masks depend on companion generated SDMA 4.4.2 offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_offset.h`, to bind names such as `SDMA_RLC6_RB_CNTL` to actual register addresses. This `_sh_mask.h` file defines bit positions only; it does not define register offsets, base indices, reset defaults, legal enum values, or access semantics.

Expected consumers are AMDGPU SDMA queue, scheduler, VM, reset, and diagnostics code that uses the generated ASIC register naming convention. Common AMD register helpers often token-paste register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms, so both the numeric values and exact macro spelling are part of the API contract.

## Risks and Edge Cases

- The first line is a chunk-boundary split. `SDMA_RLC4_RB_CNTL` shift definitions and all earlier masks except `RB_VMID_MASK` are outside the requested range.
- The file ends at line 3300. There is no next in-file chunk after `SDMA_RLC7_MIDCMD_CNTL`, but merged documentation still needs earlier chunks for the full file context and include guard.
- Generated shift/mask constants are not locally validated. A wrong shift, mask, or macro name can compile cleanly while packing or decoding the wrong MMIO bits.
- Several fields control queue enablement, VMID selection, pointer writeback, doorbell signaling, AQL packet interpretation, context switching, and preemption. Misuse by consumers can hang a queue, lose host write-pointer updates, corrupt context restore state, or misattribute commands to the wrong VMID.
- Multi-bit selector or size fields expose width and position only. This chunk does not state legal values for ring size, writeback timer, polling frequency, IB size, AQL packet size, packet step, split state, exception code, or outstanding-watermark thresholds.
- Status, captured, pending, idle, and error/log fields may have sticky, read-clear, write-one-to-clear, or hardware-updated behavior that is not visible here. Correct access semantics require external register documentation or existing driver access patterns.
- Address fields have alignment masks. Callers must provide aligned DMA/GPU addresses before applying shifts and masks; the header does not guard against truncation of low bits.
- `L`-suffixed masks with high bits set, such as `0x80000000L`, should be handled with unsigned MMIO types in consumers to avoid signed-integer surprises.
- RLC4 through RLC7 are structurally nearly identical. Copy/paste or generated-table drift can easily mix a field from the wrong RLC queue instance while still compiling.

## Unresolved Cross-Chunk References

- Previous lines are required to complete `SDMA_RLC4_RB_CNTL`, including its comment, all shift definitions, and masks before `RB_VMID_MASK`.
- Earlier chunks in this file are required to document SDMA global, GFX/PAGE, and RLC0-RLC3 field families and to recover the opening include guard.
- The companion SDMA 4.4.2 offset header is required to map these field masks to MMIO addresses.
- Runtime SDMA driver code is required to resolve setup order, reset and freeze interactions, preemption sequencing, doorbell behavior, polling intervals, writeback timing, AQL packet semantics, and status/error clear rules.
- The generator or authoritative hardware register database is not visible in this chunk, so semantic interpretation beyond names, masks, and bit positions remains externally defined.

