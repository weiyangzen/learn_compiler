# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_28a2a52d8781_0001: lines 1-2570
- chunk_418688c2fdc7_0002: lines 2571-2956

## Synthesized Findings

### chunk_28a2a52d8781_0001 lines 1-2570

# Chunk Research: chunk_28a2a52d8781_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated AMD SDMA2 4.2.2 shift/mask header. It contains the AMD MIT-style license, opens the `_sdma2_4_2_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks in the `sdma2_sdma2dec` address block.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or runtime initialization. It covers public SDMA2 registers, context-register access maps, power/clock/control/status fields, UTCL1/XNACK/page-fault fields, performance/error/IOV/ULV fields, the complete GFX and PAGE queue field sets, complete RLC0 through RLC4 queue field sets, and most of the RLC5 queue field set. The chunk ends at the comment marker `//SDMA2_RLC5_MIDCMD_CNTL`; the actual `SDMA2_RLC5_MIDCMD_CNTL__*` definitions start on the next source line outside this requested range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `SDMA2_<REGISTER>__<FIELD>__SHIFT` and `SDMA2_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the low bit position for a field. `*_MASK` constants encode the field's 32-bit mask, usually with an `L` suffix.
- Lines 1-2570 contain 2,123 visible `#define` directives: 1 include-guard macro plus 1,061 shift macros and 1,061 mask macros.
- Simple full-register fields appear as `VALUE`, `DATA`, `OFFSET`, `ADDR`, `SIZE`, or `DUMMY` with full-width masks such as `0xFFFFFFFFL`; these still form part of the same generated bitfield API.
- Register access class maps are represented by packed bit maps such as `SDMA2_CONTEXT_REG_TYPE0..3` and `SDMA2_PUB_REG_TYPE0..3`, where each bit names a context/public register included in that type.

Major visible register families include:

- Microcode, VM, virtualization, and function identity: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VM_CNTL`, `SDMA2_VM_CTX_LO/HI`, `SDMA2_VM_CTX_CNTL`, `SDMA2_ACTIVE_FCN_ID`, `SDMA2_VIRT_RESET_REQ`, and `SDMA2_VF_ENABLE`.
- Context/public register type maps: `SDMA2_CONTEXT_REG_TYPE0..3` and `SDMA2_PUB_REG_TYPE0..3`, which enumerate GFX context registers, public control/status registers, UTCL1 registers, error/perf registers, and IOV/ULV registers.
- Public SDMA controls and status: `SDMA2_MMHUB_CNTL`, `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_CNTL`, `SDMA2_CHICKEN_BITS`, `SDMA2_GB_ADDR_CONFIG`, read-pointer/IB fetch registers, `SDMA2_STATUS_REG`, `SDMA2_STATUS1_REG`, `SDMA2_STATUS2_REG`, and `SDMA2_STATUS3_REG`.
- Firmware/debug/error controls: `SDMA2_F32_CNTL`, `SDMA2_FREEZE`, phase quantum registers, EDC config/counter/clear fields, atomic controls and preop data, error log, dummy registers, F32 counter, and unbreakable control.
- UTCL1, page-fault, and XNACK handling: `SDMA2_UTCL1_CNTL`, `SDMA2_UTCL1_WATERMK`, read/write status fields, invalidation fields, read/write XNACK address/vector fields, timeout limits, and page request attributes.
- Ordering, physical address, performance, and isolation: `SDMA2_RELAX_ORDERING_LUT`, `SDMA2_PHYSICAL_ADDR_LO/HI`, `SDMA2_PERFMON_CNTL`, perfcounter result/range fields, credit control, `SDMA2_GPU_IOV_VIOLATION_LOG`, `SDMA2_ULV_CNTL`, EA DBIT address data/index, and `SDMA2_GPU_IOV_VIOLATION_LOG2`.
- Queue context families: the GFX and PAGE queues plus RLC0 through RLC5 define repeated fields for ring-buffer control/base/read/write pointers, write-pointer polling, IB control/base/size/offset, skip/context status, doorbell/log/offset, watermarks, CSA addresses, preemption, dummy registers, AQL control, minor pointer updates, and mid-command data words.
- The RLC blocks are regular instance copies. Within this chunk, RLC0 through RLC4 include their `MIDCMD_CNTL` shift/mask definitions, while RLC5 only reaches `MIDCMD_DATA8` before the chunk boundary comment for `MIDCMD_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by driver code through compile-time macro expansion.

The typical consuming flow is:

1. An SDMA implementation includes `sdma2_4_2_2_offset.h` for register offsets and this file for field shifts/masks.
2. Register access code builds an MMIO address from the matching offset macro, often through `SOC15_REG_OFFSET(...)`, per-engine base arithmetic, or direct offset tables.
3. Field helper macros such as `REG_SET_FIELD` or `REG_GET_FIELD` paste the register and field names into `SDMA2_<REGISTER>__<FIELD>_MASK` and `SDMA2_<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is written to or read from SDMA hardware with `RREG32`/`WREG32` style helpers.

This chunk therefore affects runtime behavior indirectly. Incorrect masks or shifts can cause consumers to set the wrong SDMA control bits, misinterpret status bits, program ring-buffer/IB/doorbell state incorrectly, or lose error/IOV/XNACK diagnostics while still compiling successfully.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes itself.
- Its constants define how consumers pack and unpack SDMA2 MMIO register fields.
- Hardware state reached through consumers includes SDMA microcode access, VM and virtualization state, clock/power state, trap and interrupt enables, ring buffers, indirect buffers, write-pointer polling, doorbells, preemption, AQL mode, UTCL1 translation and XNACK state, EDC counters, performance counters, GPU IOV violation logging, and ULV interrupt/status state.
- Queue field definitions are highly replicated across GFX, PAGE, and RLC queue families. Their identical bit layouts allow consumers to reuse queue programming logic across queue instances, but only if prefix and offset selection are paired correctly.
- Context/public register type bitmaps represent hardware-visible save/restore or access classifications; changing those bit assignments would affect which SDMA registers are treated as part of each register group.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes this header with `sdma2_4_2_2_offset.h` and the other SDMA engine headers. It uses SDMA register offsets and field helpers for golden settings, engine setup, ring/IB enablement, power/clock control, trap setup, and EDC configuration.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header with the matching SDMA2 offset header for Arcturus KFD SDMA queue handling. It computes per-engine/per-RLC register offsets and programs queue MQD state.
- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_offset.h`, which supplies `mmSDMA2_*` offsets and `*_BASE_IDX` values. This chunk supplies field layout only.
- Macro consumers depend on AMD register helpers from the amdgpu/SOC15 infrastructure, including patterns such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, and `WREG32`.
- Neighbor generated headers for `sdma0`, `sdma1`, and `sdma3` through `sdma7` provide parallel engine-specific names. Cross-engine code often assumes comparable layouts while selecting an engine-specific prefix or base offset.
- Broader comparison points include combined GC/SDMA register headers such as `gc_10_3_0_sh_mask.h` and `sdma_4_4_0_sh_mask.h`, which contain similarly named SDMA2 field definitions for other ASIC register packaging.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can preserve compilation while causing writes to affect the wrong hardware bits.
- Shift/mask pairing must remain exact. Each field needs both `__SHIFT` and `_MASK` definitions with matching names; validators must account for the line-range cutoff before reporting the final `SDMA2_RLC5_MIDCMD_CNTL` comment as an incomplete local definition.
- Prefixes are semantic. `SDMA2_GFX_*`, `SDMA2_PAGE_*`, and `SDMA2_RLCn_*` may share identical field layouts, but token-pasting consumers require the exact generated register prefix.
- The RLC queue blocks are instance-regular. Copying a field layout across the wrong instance name or mismatching it with the wrong offset macro can target the wrong KFD/SDMA queue.
- Reserved fields are visible as masks in some registers. They should not be treated as safe writable controls without the hardware programming guide or generated defaults.
- Several fields describe status, fault, IOV, EDC, or interrupt-clear behavior. Read/modify/write code must know whether a bit is read-only, write-one-to-clear, sticky, or latched; this header does not encode access type.
- Full-width masks such as `0xFFFFFFFFL` are intentional for data/address/pointer registers. Static analysis should not flag them as overly broad without checking the register semantics.
- This generated header opens its include guard in this chunk and closes later in the file, so lines 1-2570 are not a standalone compilable header.
- Manual edits are high risk. These macros are generated hardware ABI data and should normally be regenerated from the authoritative register database rather than hand-adjusted.

## Unresolved Cross-Chunk References

- The `SDMA2_RLC5_MIDCMD_CNTL` register starts at the final line as a comment only. Its `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions begin after line 2570 and are outside this chunk.
- The remainder of `sdma2_4_2_2_sh_mask.h` after line 2570 contains the rest of RLC5, RLC6/RLC7 queue field definitions, additional trailing generated content, and the closing `#endif`.
- Offset values, base indexes, and absolute MMIO addresses require `sdma2_4_2_2_offset.h` plus SOC15 base-address data; they cannot be resolved from this shift/mask chunk alone.
- Runtime access rules for fields such as reserved bits, status bits, fault logs, clear bits, and doorbell capture bits require hardware documentation or consuming driver code beyond this chunk.
- The source generator or ASIC register database that explains repeated layouts, gaps, reserved masks, and per-register access attributes is not visible here.


### chunk_418688c2fdc7_0002 lines 2571-2956

# Chunk Research: chunk_418688c2fdc7_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final segment of a generated AMD SDMA2 4.2.2 register shift/mask header. It contains preprocessor constants only: 300 `#define` entries, split evenly between 150 `__SHIFT` constants and 150 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization paths, or runtime side effects in this line range.

The visible range starts by completing `SDMA2_RLC5_MIDCMD_CNTL` from the previous queue block, then defines the full `SDMA2_RLC6_*` and `SDMA2_RLC7_*` RLC queue bitfield namespaces, and ends with the file's closing `#endif`.

## APIs And Exported Surface

The exported API is a generated macro namespace for packing and extracting fields in SDMA2 RLC queue registers:

- `SDMA2_RLCn_REGISTER__FIELD__SHIFT` gives the field bit offset.
- `SDMA2_RLCn_REGISTER__FIELD_MASK` gives the field mask value.

The chunk exposes complete field definitions for SDMA2 RLC queue 6 and queue 7. Both queue blocks have the same visible register-field layout:

- Ring-buffer setup and pointer registers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Write-pointer polling controls: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer controls and state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue/context state registers: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`, `DUMMY_REG`, and `WATERMARK`.
- Doorbell and context-save addressing: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `CSA_ADDR_HI`.
- AQL and mid-command state: `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.

The first eight lines complete the previous `SDMA2_RLC5_MIDCMD_CNTL` register by defining `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shifts and masks. That register's comment and earlier RLC5 data registers are outside the chunk.

## Control Flow

There is no C control flow in this chunk. The only ordering is declarative and mirrors the hardware register layout:

1. Complete the tail of `SDMA2_RLC5_MIDCMD_CNTL`.
2. Define the full `SDMA2_RLC6_*` field-mask block.
3. Define the full `SDMA2_RLC7_*` field-mask block.
4. Close the include guard with `#endif`.

Runtime behavior is supplied by AMDGPU/KFD code that includes this header and uses these constants with MMIO read/write helpers, register-offset macros, and queue-management logic.

## State And Data Model

This chunk models SDMA RLC hardware queue state indirectly. It does not allocate or mutate software state.

Important hardware state described by the fields includes:

- Ring-buffer enablement and identity: `RB_ENABLE`, `RB_SIZE`, `RB_PRIV`, and `RB_VMID`.
- Endianness/swapping and writeback policy: `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, and `RPTR_WRITEBACK_TIMER`.
- Ring and indirect-buffer pointers/addresses: low and high halves of base, read pointer, write pointer, writeback, polling, CSA, and IB addresses.
- Doorbell state: queue doorbell enable/captured bits, doorbell offset, logged doorbell data, and backend error indication.
- Execution/context status: selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable fields.
- Queue progress and scheduling controls: skip count, remaining IB size, preempt request, watermark read/write outstanding counts, AQL packet sizing, packet step, and minor pointer update enablement.
- Mid-command snapshot fields: full-width `MIDCMD_DATA0` through `MIDCMD_DATA8` payload registers plus `MIDCMD_CNTL` validity, copy mode, split state, and preemption permission.

Most address fields expose alignment constraints through low-bit shifts and masks. Examples include `RB_RPTR_ADDR_LO`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `RB_WPTR_POLL_ADDR_LO` using shift `0x2` with masks ending in `...FFFC`, while `IB_BASE_LO` uses shift `0x5` and mask `0xFFFFFFE0`.

## Dependencies

- The chunk depends on the C preprocessor and the include guard opened earlier in `sdma2_4_2_2_sh_mask.h`; this range only contains the closing `#endif`.
- These shift/mask constants are paired with register-address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_offset.h`. In that sibling file, the visible RLC6 addresses run from `mmSDMA2_RLC6_RB_CNTL` at `0x0340` through `mmSDMA2_RLC6_MIDCMD_CNTL` at `0x0389`, and RLC7 from `mmSDMA2_RLC7_RB_CNTL` at `0x0398` through `mmSDMA2_RLC7_MIDCMD_CNTL` at `0x03e1`.
- In-tree include users include AMDGPU SDMA/KFD paths such as `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`.
- `amdgpu_amdkfd_arcturus.c` computes per-engine/per-queue SDMA RLC register offsets from the `mmSDMA*_RLC0_RB_CNTL` base and queue stride; these macros provide field meanings once the address is selected.
- The semantic access rules for each register field come from SDMA hardware documentation and the driver call sites. This header encodes bit layout, not read-only/write-one-to-clear/reset-default ownership rules.

## Risks And Review Notes

- This is generated hardware contract data. Manual changes to a shift or mask can compile cleanly while causing incorrect MMIO programming.
- The chunk starts mid-register at `SDMA2_RLC5_MIDCMD_CNTL`; any standalone analysis must avoid treating the RLC5 queue block as complete here.
- `SDMA2_RLC6_*` and `SDMA2_RLC7_*` are mechanically duplicated. Pattern similarity helps auditing, but a prefix or mask drift between queues would be easy to miss in review.
- Several fields are operationally sensitive: enabling ring buffers, doorbells, write-pointer polling, AQL, IB preemption, and context-save addresses can affect live queue execution.
- Address and pointer fields encode alignment in masks rather than type constraints. Call sites must preserve required alignment before shifting or masking values into registers.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with the `L` suffix rely on consumers using appropriate unsigned 32-bit register values; signed promotion assumptions would be risky.
- Some status-like names and control-like names share the same macro style. The header does not distinguish safe read-only status from fields that trigger hardware actions when written.
- Compared with nearby SDMA generations visible elsewhere in the tree, this 4.2.2 chunk exposes only `MIDCMD_DATA0` through `MIDCMD_DATA8` and a smaller `RB_AQL_CNTL` field set. Cross-generation reuse must not assume newer SDMA masks or extra mid-command data registers exist here.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//SDMA2_RLC5_MIDCMD_CNTL` comment and surrounding `SDMA2_RLC5_*` queue definitions before the visible tail at lines 2571-2578.
- Earlier chunks in this file define `SDMA2_RLC0_*` through most of `SDMA2_RLC5_*`, plus the include guard opening and file-level context.
- The matching register-address definitions are outside this source file in `sdma2_4_2_2_offset.h`.
- Runtime readers/writers, queue setup sequencing, and register access semantics live in AMDGPU/KFD source files outside this generated mask header.

