# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d49aa1562005_0001: lines 1-2570
- chunk_ffe6a28c3d1c_0002: lines 2571-2956

## Synthesized Findings

### chunk_d49aa1562005_0001 lines 1-2570

# Chunk Research: chunk_d49aa1562005_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`  
Line range: 1-2570

## Scope And Role

This chunk is the first 2,570 lines of the generated AMD SDMA7 4.2.2 shift/mask register header. It contains the license banner, include guard `_sdma7_4_2_2_SH_MASK_HEADER`, the `sdma7_sdma7dec` address-block marker, and a large set of `#define` constants that describe bit shifts and bit masks for SDMA7 memory-mapped registers.

The file is declarative hardware metadata, not executable C. Each register field is exposed as paired macros named like `SDMA7_<REGISTER>__<FIELD>__SHIFT` and `SDMA7_<REGISTER>__<FIELD>_MASK`. Consumers combine these constants with matching register-address macros from `sdma7_4_2_2_offset.h` and register access helpers such as `RREG32`/`WREG32` in AMD GPU code.

The requested range ends inside the SDMA7 RLC queue register template. It completes the `SDMA7_RLC5_MIDCMD_CNTL` masks and then the next register family, `SDMA7_RLC6_RB_CNTL`, begins immediately after line 2570.

## APIs And Visible Macros

There are no functions, structs, enums, inline helpers, or runtime APIs in this chunk. The exported surface is preprocessor constants.

Top-level/public SDMA7 register field macro groups covered here include:

- Microcode and VM setup: `SDMA7_UCODE_ADDR`, `SDMA7_UCODE_DATA`, `SDMA7_VM_CNTL`, `SDMA7_VM_CTX_LO`, `SDMA7_VM_CTX_HI`, and `SDMA7_VM_CTX_CNTL`.
- SR-IOV/virtualization identity and reset: `SDMA7_ACTIVE_FCN_ID`, `SDMA7_VIRT_RESET_REQ`, `SDMA7_VF_ENABLE`, `SDMA7_GPU_IOV_VIOLATION_LOG`, and `SDMA7_GPU_IOV_VIOLATION_LOG2`.
- Context and public register type maps: `SDMA7_CONTEXT_REG_TYPE0` through `SDMA7_CONTEXT_REG_TYPE3`, and `SDMA7_PUB_REG_TYPE0` through `SDMA7_PUB_REG_TYPE3`. These encode which SDMA context/public registers correspond to bits in type-map registers.
- Global control/status: `SDMA7_MMHUB_CNTL`, `SDMA7_CONTEXT_GROUP_BOUNDARY`, `SDMA7_POWER_CNTL`, `SDMA7_CLK_CTRL`, `SDMA7_CNTL`, `SDMA7_CHICKEN_BITS`, `SDMA7_CHICKEN_BITS_2`, `SDMA7_GB_ADDR_CONFIG`, and `SDMA7_GB_ADDR_CONFIG_READ`.
- Fetch, program, and status registers: `SDMA7_RB_RPTR_FETCH_HI`, `SDMA7_RB_RPTR_FETCH`, `SDMA7_IB_OFFSET_FETCH`, `SDMA7_PROGRAM`, `SDMA7_STATUS_REG`, `SDMA7_STATUS1_REG`, `SDMA7_STATUS2_REG`, and `SDMA7_STATUS3_REG`.
- Power, clocking, scheduling, and firmware controls: `SDMA7_FREEZE`, `SDMA7_F32_CNTL`, `SDMA7_F32_COUNTER`, `SDMA7_PHASE0_QUANTUM`, `SDMA7_PHASE1_QUANTUM`, `SDMA7_PHASE2_QUANTUM`, `SDMA_POWER_GATING`/`SDMA_PGFSM_*` presence bits in `SDMA7_PUB_REG_TYPE1`, and `SDMA7_ULV_CNTL`.
- Memory/translation/cache interfaces: `SDMA7_UTCL1_CNTL`, `SDMA7_UTCL1_WATERMK`, `SDMA7_UTCL1_RD_STATUS`, `SDMA7_UTCL1_WR_STATUS`, `SDMA7_UTCL1_INV0`, `SDMA7_UTCL1_INV1`, `SDMA7_UTCL1_INV2`, `SDMA7_UTCL1_RD_XNACK*`, `SDMA7_UTCL1_WR_XNACK*`, `SDMA7_UTCL1_TIMEOUT`, `SDMA7_UTCL1_PAGE`, and `SDMA7_PHYSICAL_ADDR_*`.
- Atomic, ordering, burst, credit, error, and performance controls: `SDMA7_ATOMIC_CNTL`, `SDMA7_ATOMIC_PREOP_LO`, `SDMA7_ATOMIC_PREOP_HI`, `SDMA7_RELAX_ORDERING_LUT`, `SDMA7_RD_BURST_CNTL`, `SDMA7_BA_THRESHOLD`, `SDMA7_CRD_CNTL`, `SDMA7_ERROR_LOG`, `SDMA7_EDC_CONFIG`, `SDMA7_EDC_COUNTER`, `SDMA7_EDC_COUNTER_CLEAR`, `SDMA7_PERFMON_CNTL`, `SDMA7_PERFCOUNTER0_RESULT`, `SDMA7_PERFCOUNTER1_RESULT`, and `SDMA7_PERFCOUNTER_TAG_DELAY_RANGE`.
- Miscellaneous data/index/dummy registers: `SDMA7_EA_DBIT_ADDR_DATA`, `SDMA7_EA_DBIT_ADDR_INDEX`, `SDMA7_PUB_DUMMY_REG0` through `SDMA7_PUB_DUMMY_REG3`, `SDMA7_UNBREAKABLE`, `SDMA7_HBM_PAGE_CONFIG`, `SDMA7_ID`, `SDMA7_VERSION`, and `SDMA7_UCODE_CHECKSUM`.

Queue-context register families covered in this chunk:

- `SDMA7_GFX_*`: GFX queue ring-buffer, IB, doorbell, watermark, context status, context save area, preempt, AQL, minor pointer update, and mid-command data/control masks.
- `SDMA7_PAGE_*`: PAGE queue equivalents for the same queue-context template.
- `SDMA7_RLC0_*` through `SDMA7_RLC4_*`: complete RLC queue-context template instances.
- `SDMA7_RLC5_*`: complete through `SDMA7_RLC5_MIDCMD_CNTL` at the end of this chunk.

The repeated queue-context template exposes fields for:

- Ring buffer enable/size/swap/writeback/timer/privilege/VMID.
- Ring base, read pointer, write pointer, and high-address halves.
- Write-pointer polling enable/swap/F32 polling/frequency/idle count and polling address.
- IB enable/swap/switch-inside-IB/command VMID, IB read pointer, IB offset, base, and size.
- Skip count, selected/idle/expired/exception/context-switch/preempt status, doorbell enable/capture, doorbell log, and doorbell offset.
- Read/write outstanding watermarks, CSA address, IB sub-remaining size, IB preempt bit, dummy value, AQL enable/packet size/step, minor pointer update enable, nine mid-command data registers, and mid-command control flags.

## Control Flow

This chunk has no runtime control flow. Its only compile-time control is the include guard:

- `#ifndef _sdma7_4_2_2_SH_MASK_HEADER`
- `#define _sdma7_4_2_2_SH_MASK_HEADER`

The rest of the chunk is a flat sequence of register comments followed by `#define` constants. The comments act as section markers, for example `//SDMA7_CNTL` or `//SDMA7_RLC3_RB_CNTL`.

Logical organization is still visible:

- Lines near the top define global/public SDMA7 control and status register fields.
- The middle defines execution, memory translation, error, performance, and virtualization fields.
- Later lines define one queue-context layout repeatedly for GFX, PAGE, and RLC queues. These repeated families strongly imply that driver code can use queue-id-based offsets from the companion offset header while using the same field semantics across queues.

## State And Data Mutation

There is no mutable state in this chunk. The macros describe state held by SDMA7 hardware registers.

Important hardware state surfaces represented here include:

- Firmware/microcode address and data windows via `SDMA7_UCODE_ADDR` and `SDMA7_UCODE_DATA`.
- VM and privilege state through VM context address/control fields, VMID fields, UTCL1 invalidation fields, XNACK fields, and physical address fields.
- Virtualization state through VF/PF bits, VFID fields, reset request bits, and GPU IOV violation logs.
- Engine control state through trap, UTCL1 enable, semaphore wait interrupt, data/fence swap, mid-command preempt/world switch, auto context switch, context-empty interrupt, frozen interrupt, and IB preempt interrupt bits in `SDMA7_CNTL`.
- Power/clock state through memory power controls, clock soft overrides, freeze/F32 freeze bits, phase quantum registers, power-gating presence bits, and ULV status/interrupt fields.
- Queue state through ring buffer pointers, IB pointers, doorbells, write-pointer polling, context status, preempt flags, AQL controls, and mid-command save/restore data.
- Error/diagnostic state through status registers, EDC configuration/counters, error logs, performance counters, and debug/dummy registers.

All constants use `L`-suffixed integer masks such as `0xFFFFFFFFL`. Callers must apply masks and shifts consistently when packing or extracting 32-bit register fields.

## Dependencies

Direct dependencies inside this chunk are minimal:

- Standard C preprocessor support for include guards and macro definitions.
- No local includes appear in the requested range.
- No types or functions are referenced directly by this header chunk.

Operational dependencies are external to this chunk:

- Companion SDMA7 address definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_offset.h`, provide the `mmSDMA7_*` register addresses that pair with these field masks.
- AMD GPU driver register access paths provide read/write helpers and address translation macros. A visible include-site is `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, which includes `sdma7/sdma7_4_2_2_offset.h` and this mask header alongside SDMA0-SDMA6 equivalents.
- The generated naming convention must remain aligned with sibling SDMA engine headers (`sdma0_4_2_2_sh_mask.h` through `sdma6_4_2_2_sh_mask.h`) because common code can select an SDMA engine and queue while expecting equivalent field meanings.

## Risks And Maintenance Notes

This is hardware-generated register metadata. Manual edits are risky because a single incorrect shift or mask changes how the driver programs hardware registers.

The header exposes many full-width masks and several partially aligned address fields:

- Full-width `VALUE`, `DATA`, `ADDR`, `OFFSET`, and `PERF_COUNT` masks leave correctness to the caller's register choice and access width.
- Address fields often start at bit 2 or bit 5, for example queue read-pointer writeback and IB base low fields. Callers must not pass unaligned addresses or forget the implied low-bit zeroing.
- Split 64-bit state is represented as separate low/high 32-bit registers. Caller ordering and atomicity matter when programming ring bases, pointers, CSA addresses, and polling addresses.

Several registers contain reserved masks. Code should preserve reserved bits unless hardware documentation or generation rules explicitly say a write value is safe.

The queue-context families are highly repetitive. Copy/paste or generated-name mistakes are easy to miss in review because `GFX`, `PAGE`, and `RLC<n>` blocks intentionally share nearly identical field layouts.

Virtualization and IOV fields (`VF`, `VFID`, reset request, violation logs, VMID fields) are security-sensitive. Wrong masks could expose or corrupt another virtual function's queue/register state.

Status, EDC, timeout, XNACK, and performance counter fields are diagnostic and reliability-sensitive. Incorrect decoding can mislead fault handling even when it does not directly program the engine.

The chunk boundary is not a natural file boundary. Consumers of this research should not treat the line range as the full SDMA7 mask header.

## Unresolved Cross-Chunk References

`SDMA7_RLC6_*` begins immediately after line 2570. The RLC6 queue-context template is not covered by this chunk, and later lines likely continue the same pattern seen for RLC0-RLC5.

The full file has 2,956 lines, so the include guard close and remaining register families are outside this chunk. The final per-file report must account for the tail of the header before describing the full exported macro surface.

The companion offset header is not part of this chunk. Any complete explanation of register access must merge this report with the corresponding `sdma7_4_2_2_offset.h` research or direct inspection.

The visible include-site in `amdgpu_amdkfd_arcturus.c` uses all SDMA engine register headers together. Cross-file analysis is needed to identify exactly which of these SDMA7 field masks are referenced by active code paths, which are only generated for completeness, and whether queue programming uses the repeated RLC field names directly or through engine/queue offset arithmetic.


### chunk_ffe6a28c3d1c_0002 lines 2571-2956

# Chunk Research: chunk_ffe6a28c3d1c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final region of a generated AMD SDMA7 register shift/mask header. It contains only preprocessor constants and one closing `#endif`; there are no functions, structs, enums, executable statements, or runtime initialization paths.

The line range starts inside the `SDMA7_RLC5_MIDCMD_CNTL` register block, providing only that register's field shifts and masks. It then covers complete and mechanically parallel field definitions for the `SDMA7_RLC6_*` and `SDMA7_RLC7_*` RLC queue/register contexts. The range ends at the file's closing include-guard `#endif`.

Within the requested range there are 300 `#define` entries: 150 `__SHIFT` constants and 150 `_MASK` constants. The visible register-comment blocks include 42 RLC6 registers and 42 RLC7 registers, plus the partial RLC5 mid-command control block at the start.

## APIs And Exported Surface

The exported surface is a C preprocessor macro namespace for bitfield packing and extraction. Each visible field is represented by:

- `SDMA7_<context>_<register>__<field>__SHIFT`, the bit offset.
- `SDMA7_<context>_<register>__<field>_MASK`, the register-width mask.

The partial `SDMA7_RLC5_MIDCMD_CNTL` block exposes `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

The complete `SDMA7_RLC6_*` and `SDMA7_RLC7_*` blocks expose the same register-field families for two RLC contexts:

- Ring-buffer setup and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Write-pointer polling and writeback address state: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Scheduling and context state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`.
- Doorbell and queue status: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Memory/context-save and tuning state: `WATERMARK`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `RB_AQL_CNTL`.
- Mid-command capture/control registers: `MIDCMD_DATA0` through `MIDCMD_DATA8`, plus `MIDCMD_CNTL`.

This file supplies only field layout macros. The companion address macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma7/sdma7_4_2_2_offset.h`, where the corresponding `mmSDMA7_RLC6_*` and `mmSDMA7_RLC7_*` register offsets are defined.

## Control Flow

There is no runtime control flow in this chunk. The declaration order is the hardware register order:

1. Finish the already-started `SDMA7_RLC5_MIDCMD_CNTL` field definitions.
2. Define all visible `SDMA7_RLC6_*` field shifts and masks, from `RB_CNTL` through `MIDCMD_CNTL`.
3. Repeat the same field pattern for `SDMA7_RLC7_*`.
4. Close the header guard with `#endif`.

Runtime behavior is supplied by consumers elsewhere in the AMDGPU driver that include this header and use the constants with register read, write, field extraction, and read-modify-write helpers.

## State And Data Model

The chunk models hardware register state indirectly. It does not allocate software state or mutate data by itself.

The represented state domains are SDMA ring and execution context state:

- Ring-buffer enablement, size, byte swapping, privilege, VMID, and read-pointer writeback controls in `RB_CNTL`.
- 32-bit and high-word address/pointer fields for ring base, read pointer, write pointer, polling addresses, context-save area, and indirect-buffer base.
- Doorbell enable/capture bits, doorbell offset, backend error logging, and write-pointer update status.
- Indirect-buffer enablement, swap mode, VMID, base, offset, read pointer, size, and remaining sub-IB size.
- Context lifecycle bits including selected, idle, expired, exception, context-switch eligibility/readiness, preempted, and preempt-disable.
- Watermark fields for read and write outstanding limits.
- AQL packet configuration fields and minor pointer update enablement.
- Mid-command data capture registers with full 32-bit data fields and a control register for validity, copy mode, split state, and preemption allowance.

Most address-like low registers mask off alignment bits: for example `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`, `CSA_ADDR_LO`, and `DOORBELL_OFFSET` begin at bit 2, while `IB_BASE_LO` begins at bit 5. Consumers must preserve these alignment assumptions when composing hardware addresses.

## Dependencies

This chunk depends on broader generated-header context:

- The include guard, license/comment prologue, and earlier SDMA7 register families are outside the requested range.
- Register address constants are not present here; consumers need `sdma7_4_2_2_offset.h` for `mmSDMA7_RLC6_*`, `mmSDMA7_RLC7_*`, and the partial `mmSDMA7_RLC5_MIDCMD_CNTL` address macros.
- The macros are intended for AMDGPU SDMA code using standard register access helpers and field helpers, but no helper names are referenced directly in this chunk.
- Hardware semantics such as read-only status, write-one-to-clear behavior, firmware ownership, and reset values must come from SDMA7 hardware documentation or from the driver code that uses these macros.

There are no local includes, types, functions, or C symbols referenced by this slice.

## Risks And Review Notes

- This is generated hardware metadata. Manual changes are high risk because a wrong mask or shift can program the wrong SDMA queue field, corrupt pointer/address setup, mis-handle doorbells, or misread preemption/context status.
- RLC6 and RLC7 are mechanically parallel. Pattern drift between corresponding `SDMA7_RLC6_*` and `SDMA7_RLC7_*` definitions would be suspicious, except for their external register offsets in the companion offset header.
- Pointer and address masks encode alignment. Treating low-address fields as raw 32-bit values would lose the reserved low bits and may produce invalid queue, writeback, polling, context-save, or IB addresses.
- `RB_CNTL`, `IB_CNTL`, `DOORBELL`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `MIDCMD_CNTL` contain operational control bits, not just passive status fields. Incorrect use can enable queues, change VMID attribution, affect preemption, or alter command processing behavior.
- `CONTEXT_STATUS`, `STATUS`, and `DOORBELL_LOG` look like status/logging registers, but this chunk does not reveal whether any bits are sticky, clear-on-read, or write-one-to-clear.
- Masks use an `L` suffix. Consumers should use appropriately unsigned register-width types when shifting/composing values to avoid signedness surprises.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//SDMA7_RLC5_MIDCMD_CNTL` comment and prior `SDMA7_RLC5_*` mid-command data definitions immediately before line 2571; this chunk starts with the RLC5 control field macros but not the full RLC5 section.
- Earlier file context: contains the header guard, file prologue, and SDMA7/RLC0-RLC5 register field definitions outside this line range.
- Companion offset header: `sdma7_4_2_2_offset.h` supplies the `mmSDMA7_RLC5_MIDCMD_CNTL`, `mmSDMA7_RLC6_*`, and `mmSDMA7_RLC7_*` addresses/base-index macros needed to pair these masks with actual registers.
- External AMDGPU users: driver source files must be inspected to determine which of these fields are written during SDMA queue setup, which are read for diagnostics, and which are firmware-owned.

