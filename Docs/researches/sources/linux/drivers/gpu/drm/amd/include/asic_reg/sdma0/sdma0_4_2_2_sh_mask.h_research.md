# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_251b1cc8ba71_0001: lines 1-2560
- chunk_6ec1365ddd92_0002: lines 2561-3002

## Synthesized Findings

### chunk_251b1cc8ba71_0001 lines 1-2560

# Chunk Research: chunk_251b1cc8ba71_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h`
Line range: 1-2560

## Scope

This chunk is the first slice of the generated SDMA0 4.2.2 register shift/mask header for the `sdma0_sdma0dec` address block. It contains C preprocessor constants only: header guard setup, register-group comments, and `#define` symbols for register field bit shifts and masks.

There are no C functions, structs, storage objects, runtime branches, or direct MMIO reads/writes in this range. The visible API surface is the generated macro namespace consumed by AMDGPU register helpers and direct bit tests. The requested range contains 2,127 `#define` lines and ends before the file's closing `#endif`; the full source file continues through line 3002.

## APIs And Register Blocks

The macros follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. They describe bit layout only; absolute register addresses are supplied by the matching `sdma0_4_2_2_offset.h` header.

Lines 26-58 define base SDMA0 public fields for microcode access, VM context programming, active function/VF state, virtual reset requests, and VF enable state:

- `SDMA0_UCODE_ADDR` and `SDMA0_UCODE_DATA` expose microcode address/data windows.
- `SDMA0_VM_CNTL`, `SDMA0_VM_CTX_LO`, `SDMA0_VM_CTX_HI`, and `SDMA0_VM_CTX_CNTL` expose VM command, context address, privilege, and VMID fields.
- `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, and `SDMA0_VF_ENABLE` describe SR-IOV/PF/VF-facing control and status bits.

Lines 61-156 define context-register type bitmaps. `SDMA0_CONTEXT_REG_TYPE0` through `TYPE3` group context-save/restore membership bits for GFX ring-buffer, indirect-buffer, doorbell, status, mid-command, and reserved registers. These are not the data registers themselves; they identify which context registers belong to each generated type group.

Lines 159-352 define public-register type bitmaps. `SDMA0_PUB_REG_TYPE0` through `TYPE3` map many public SDMA0 registers into generated bitmap fields, including ucode, VM, public status/configuration, UTCL1, power, performance, IOV violation, and DBIT address registers. These fields can be used by firmware or driver logic to classify public registers by type.

Lines 353-1117 define detailed public SDMA0 register fields:

- MMHUB and address/memory configuration: `SDMA0_MMHUB_CNTL`, `SDMA0_GB_ADDR_CONFIG`, `SDMA0_GB_ADDR_CONFIG_READ`, physical address split registers, and page/hole controls.
- Power and clock control: `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA_POWER_GATING`, `SDMA_PGFSM_CONFIG`, `SDMA_PGFSM_WRITE`, `SDMA_PGFSM_READ`, `SDMA0_POWER_CNTL_IDLE`, and `SDMA0_ULV_CNTL`.
- Engine control and scheduling: `SDMA0_CNTL`, `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_PHASE0_QUANTUM`, `PHASE1_QUANTUM`, `PHASE2_QUANTUM`, `SDMA0_FREEZE`, `SDMA0_F32_CNTL`, `SDMA0_F32_COUNTER`, and `SDMA0_UNBREAKABLE`.
- Fetch/program/status surfaces: `SDMA0_RB_RPTR_FETCH_HI`, `SDMA0_RB_RPTR_FETCH`, `SDMA0_IB_OFFSET_FETCH`, `SDMA0_PROGRAM`, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, and `SDMA0_STATUS3_REG`.
- Error/correction and diagnostics: `SDMA0_EDC_CONFIG`, `SDMA0_EDC_COUNTER`, `SDMA0_EDC_COUNTER_CLEAR`, `SDMA0_ERROR_LOG`, dummy registers, and performance monitor/counter registers.
- Atomic controls: `SDMA0_ATOMIC_CNTL`, `SDMA0_ATOMIC_PREOP_LO`, and `SDMA0_ATOMIC_PREOP_HI`.
- UTCL1 and VM fault/XNACK controls: `SDMA0_UTCL1_CNTL`, `WATERMK`, read/write status, invalidation registers, read/write XNACK address/vector registers, timeout limits, and page request fields.
- GPU IOV violation logging: `SDMA0_GPU_IOV_VIOLATION_LOG` and `LOG2`.
- EA DBIT address data/index registers.

Lines 1118-1307 define the GFX queue context fields. The block covers ring buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, indirect-buffer control/base/size/offset, skip count, context status, doorbell enable/capture, context resume, queue status, doorbell log, watermarks, doorbell offset, CSA address, IB sub-remaining count, preempt request, dummy register, AQL control, minor pointer update, and mid-command data/control.

Lines 1309-1495 define an equivalent PAGE queue context block. The same major field families appear under `SDMA0_PAGE_*`: RB setup, WPTR polling, RPTR writeback, IB setup, context status, doorbell/status/log/watermarks, CSA, preempt, AQL, minor pointer update, and mid-command data/control.

Lines 1497-2435 define complete repeated RLC queue context blocks for `SDMA0_RLC0` through `SDMA0_RLC4`. Each instance mirrors the PAGE/GFX queue shape: ring-buffer control and addresses, indirect-buffer controls, context status, doorbell, status/log/watermark, CSA address, preempt, AQL, minor pointer update, and mid-command state.

Lines 2437-2560 begin the `SDMA0_RLC5` queue block. The visible part runs from `SDMA0_RLC5_RB_CNTL` through `SDMA0_RLC5_CSA_ADDR_LO`; the high CSA address and the rest of RLC5 continue after this chunk.

## Control Flow

This chunk has no executable control flow. Runtime behavior comes from consumers that combine these masks/shifts with offset macros and MMIO helpers.

A concrete consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, which includes this header with `sdma0_4_2_2_offset.h`. In that code, queue management computes an SDMA engine base and RLC queue stride from `mmSDMA0_RLC*` offsets, disables `RB_ENABLE`, polls `SDMA0_RLC0_CONTEXT_STATUS__IDLE_MASK`, writes doorbell/RB/IB/CSA-related registers, toggles `SDMA0_RLC0_MINOR_PTR_UPDATE`, and re-enables the ring using `REG_SET_FIELD` and direct mask operations.

The hardware flows represented by field names include:

- Microcode load/checksum and F32 halt/step/freeze control.
- VM context programming, UTCL1 invalidation, XNACK recording, page request handling, and physical address lookup state.
- SDMA public power, clock, gating, ULV, and PGFSM transitions.
- Ring-buffer and indirect-buffer queue setup for GFX, PAGE, and RLC queues.
- Doorbell enable/capture/logging and write-pointer polling.
- Context save/restore, preemption, mid-command capture, and AQL packet handling.
- EDC counters, performance counters, IOV violation logging, and public status/error diagnostics.

Required sequencing, polling, write-one-to-clear behavior, and hardware side effects are not encoded here.

## State And Data Effects

The chunk itself defines immutable compile-time constants. The runtime state represented by the constants includes:

- Queue configuration: RB enable/size/swap/writeback timer, RB base, RPTR/WPTR, WPTR polling address/frequency, IB enable/base/size/offset, VMID, privilege, AQL packet sizing, and minor pointer update control.
- Queue status: selected/idle/expired/exception/context-switch/preempt state, doorbell capture, WPTR update pending/fail counts, watermarks, and mid-command data-valid/split/preempt fields.
- SDMA-wide configuration: global control bits, UTC L1, trap/interrupt enables, data/fence swap, auto context switch, copy efficiency, burst/read thresholds, relaxed ordering, and clock/power settings.
- VM/UTCL1 state: invalidation vectors, XNACK address/VMID/vector, page faults/null pages, redo/invack delays, FIFO empty/full indicators, page request type, and physical address validity/dirty bits.
- Diagnostics and counters: EDC source bits and clear register, performance select/enable/clear/count fields, status registers, error logs, IOV violation status/address/VFID, and dummy/spare values.

Because the macros are untyped preprocessor constants, consumers must pair each field with the correct register, SDMA engine, queue instance, and ASIC generation.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_offset.h`; it provides the `mmSDMA0_*` register offsets and base indices that make these masks addressable.
- The exact header is directly included by `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, alongside SDMA1-SDMA7 4.2.2 offset/mask headers for the other engines.
- Consumers depend on AMDGPU register helper conventions such as `REG_SET_FIELD`, `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, and direct `MASK` tests.
- The RLC queue blocks depend on a repeated register layout: Arcturus KFD code computes queue offsets using the stride between `mmSDMA0_RLC1_RB_CNTL` and `mmSDMA0_RLC0_RB_CNTL`, then applies the same `SDMA0_RLC0_*` masks to the selected queue window.
- Field correctness depends on generated ASIC register specifications. The repeated GFX/PAGE/RLC patterns and paired SDMA0-SDMA7 headers indicate this file should be regenerated from the authoritative register database rather than manually edited.

## Risks And Invariants

- The primary invariant is exact shift/mask fidelity. A wrong bit position silently programs or tests the wrong hardware bit while still compiling.
- Repeated queue blocks create copy/generation risk. GFX, PAGE, RLC0-RLC5, and later RLC6-RLC7 use near-identical fields, so an instance prefix or mask error can affect one queue family without affecting others.
- The requested chunk ends mid-block. `SDMA0_RLC5_CSA_ADDR_LO` is present, but the high CSA address and later RLC5 fields are outside this range.
- High-bit and full-width masks such as `0x80000000L` and `0xFFFFFFFFL` require width-preserving unsigned register operations. Signed arithmetic or ad hoc extraction can introduce sign-extension or truncation bugs.
- Several fields likely have hardware side effects, including reset, enable, preempt, clear, freeze, invalidate, doorbell, and performance-counter clear bits. This header cannot tell consumers whether read-modify-write is safe for those registers.
- Queue setup fields have ordering requirements visible only in consumer code. For example, disabling a ring, waiting for context idle, programming pointers/base/doorbell, and re-enabling the ring must be ordered by the queue-management code, not by these macros.
- Context/type bitmap registers and public register type registers are easy to confuse with ordinary control registers; they encode register membership/classification bits rather than configuring the named target registers directly.
- Masks for fields whose hardware name includes `MASK` or reserved fields can produce visually noisy macro names. Consumers must distinguish generated mask suffixes from semantic field names.

## Unresolved Cross-Chunk References

- The file-level closing `#endif` is outside this requested range because the source continues to line 3002.
- `SDMA0_RLC5_CSA_ADDR_HI`, `SDMA0_RLC5_IB_SUB_REMAIN`, `SDMA0_RLC5_PREEMPT`, `SDMA0_RLC5_RB_AQL_CNTL`, `SDMA0_RLC5_MINOR_PTR_UPDATE`, and `SDMA0_RLC5_MIDCMD_*` continue immediately after line 2560.
- Complete `SDMA0_RLC6` and `SDMA0_RLC7` queue blocks are after this chunk.
- Absolute register addresses and queue stride details require `sdma0_4_2_2_offset.h`.
- The runtime sequencing for Arcturus SDMA HQD load/dump/is-occupied/destroy flows is in AMDGPU/KFD source code, not in this generated mask header.
- Hardware semantics for VM invalidation, XNACK handling, power gating, EDC clear behavior, IOV logging, and performance counters require the SDMA 4.2.2 register specification or consuming driver code beyond this chunk.


### chunk_6ec1365ddd92_0002 lines 2561-3002

# Chunk Research: chunk_6ec1365ddd92_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h`
Line range: 2561-3002

## Scope

This chunk is the final portion of an AMDGPU SDMA0 register shift/mask header for the `sdma0_4_2_2` register block. It contains C preprocessor constants only: no functions, structs, data definitions, or executable control flow. The visible exports cover the tail of the SDMA0 RLC5 context, the full visible SDMA0 RLC6 context, the full visible SDMA0 RLC7 context, and the closing `#endif` for the include guard opened earlier in the file.

The macros follow the generated AMD register-header pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.
- Register comments such as `//SDMA0_RLC6_RB_CNTL` group the field constants by hardware register.

The line range starts inside the RLC5 register family and therefore only sees the RLC5 fields from `CSA_ADDR_HI` onward. Neighboring context immediately before this chunk contains earlier RLC5 fields such as `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, and `CSA_ADDR_LO`.

## APIs And Macro Surface

The public API of this chunk is the set of preprocessor names available to C/C++ code that includes this hardware register header. These names are intended to be consumed with AMDGPU register helpers such as field construction, field extraction, masked writes, golden-register programming, and low-level SDMA register setup code. The chunk does not define register offsets; it defines only field shifts and masks, which must be paired with corresponding `mmSDMA0_RLC*` or `regSDMA0_RLC*` offset macros from sibling generated headers.

RLC5 tail exports include:

- Address and size fields: `SDMA0_RLC5_CSA_ADDR_HI__ADDR`, `SDMA0_RLC5_IB_SUB_REMAIN__SIZE`, `SDMA0_RLC5_RB_WPTR_POLL_ADDR_HI__ADDR`, and `SDMA0_RLC5_RB_WPTR_POLL_ADDR_LO__ADDR`.
- Control/status-like bits: `SDMA0_RLC5_PREEMPT__IB_PREEMPT`, `SDMA0_RLC5_RB_AQL_CNTL__AQL_ENABLE`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and `SDMA0_RLC5_MINOR_PTR_UPDATE__ENABLE`.
- Scratch and mid-command fields: `SDMA0_RLC5_DUMMY_REG__DUMMY`, `SDMA0_RLC5_MIDCMD_DATA0` through `MIDCMD_DATA8`, and `SDMA0_RLC5_MIDCMD_CNTL` fields `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

RLC6 exports cover the main queue/control register set:

- Ring buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect buffer control and addressing: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Runtime status/control: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, `RB_AQL_CNTL`, and `MINOR_PTR_UPDATE`.
- Mid-command capture/control: `MIDCMD_DATA0` through `MIDCMD_DATA8` and `MIDCMD_CNTL`.

RLC7 mirrors the RLC6 API shape with the same categories and field names, replacing the `SDMA0_RLC6_` prefix with `SDMA0_RLC7_`.

Notable field shapes visible in both full RLC6 and RLC7 blocks:

- `RB_CNTL` exposes `RB_ENABLE`, `RB_SIZE`, endian/swap flags, read-pointer writeback controls, `RB_PRIV`, and `RB_VMID`.
- `RB_WPTR_POLL_CNTL` exposes `ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- `RB_RPTR_ADDR_LO` combines `RPTR_WB_IDLE` bit 0 with a dword-aligned low address field starting at bit 2.
- `IB_CNTL` exposes `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, and `CMD_VMID`.
- `CONTEXT_STATUS` exposes scheduler/context bits: `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- `DOORBELL` uses high-bit fields `ENABLE` at bit 28 and `CAPTURED` at bit 30.
- `WATERMARK` splits read and write outstanding thresholds into low and high fields.
- Address-low fields for doorbell, CSA, write-pointer polling, and IB base are aligned by masks that clear low bits (`0x...FFFC` or `0x...FFE0`).

## Control Flow

There is no runtime control flow in this chunk. Inclusion control is limited to the final `#endif` closing the file-level include guard. Once the header is included, every macro in this range is available to the translation unit subject to normal C preprocessor rules.

The operational control flow is external and inferred from the register semantics:

1. Driver code selects an SDMA RLC context register offset from offset headers.
2. Driver code composes or extracts field values using the `__SHIFT` and `_MASK` constants in this header.
3. MMIO/register helper code performs reads, writes, or masked updates against the selected hardware register.
4. Hardware interprets the bit layout for ring buffer setup, indirect-buffer processing, doorbells, context status, preemption, AQL packet handling, and mid-command state.

The repeated RLC6/RLC7 layout suggests these contexts are parallel hardware queues or runlist contexts with identical bit semantics but distinct register offsets. The chunk itself cannot determine when each context is enabled, scheduled, or programmed.

## State And Invariants

The state represented here is hardware register state, not software memory state. Important invariant patterns are visible:

- Every field has both a shift and a mask; consumers must apply the pair consistently.
- Full-width fields use shift `0x0` and mask `0xFFFFFFFFL`.
- Address low fields commonly start at bit 2 and mask off the low two bits, implying dword alignment. `IB_BASE_LO` starts at bit 5 with mask `0xFFFFFFE0L`, implying stronger alignment for IB base addresses.
- RLC6 and RLC7 have identical masks and shifts for corresponding fields, preserving a per-context replicated register contract.
- RLC5 tail fields use the same layout as the corresponding RLC6/RLC7 tail fields in this range.
- `IB_RPTR` and `IB_OFFSET` expose 22-bit dword-offset fields via shift `0x2` and mask `0x003FFFFCL`.
- `IB_SIZE`, `SKIP_CNTL`, and `IB_SUB_REMAIN` expose 20-bit size/count fields with mask `0x000FFFFFL`.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4 through 6 (`0x00000070L`), while neighboring status bits are single-bit flags.
- `MIDCMD_CNTL__SPLIT_STATE_MASK` spans bits 4 through 7 and sits between single-bit `COPY_MODE` and `ALLOW_PREEMPT`.

Because this is a generated hardware contract, the macros are expected to match silicon documentation and the companion offset/default headers exactly. Any mismatch between shift and mask, or between this header and register offsets/defaults, can produce silent register programming errors.

## Dependencies

This chunk depends on definitions and consumers outside the visible line range:

- The file-level license, include guard name, and address block comment are defined earlier in the same header.
- Register offset macros for the same logical registers are defined in sibling AMD ASIC register headers, not here. Consumers need those offsets to address the actual MMIO registers.
- Default-value headers define reset/default values for many `mmSDMA0_RLC*` registers, separate from the field layout in this chunk.
- AMDGPU SDMA implementation code uses matching register names in version-specific drivers. Visible repository references include SDMA golden-register programming for `SDMA0_RLC5_RB_WPTR_POLL_CNTL`, `SDMA0_RLC6_RB_WPTR_POLL_CNTL`, `SDMA0_RLC7_RB_WPTR_POLL_CNTL`, and read-pointer writeback address registers.
- The macros depend on standard C preprocessor semantics and integer literal sizing. Masks use an `L` suffix, so consumers should avoid assumptions that they are plain unsigned 32-bit constants without considering usual integer conversions.
- Higher-level helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, or direct bit operations are not defined in this chunk but are the likely consumers.

## Risks

The main risk is that this file appears generated and highly repetitive. Manual edits to one RLC context can desynchronize otherwise identical RLC5/RLC6/RLC7 layouts or desynchronize this mask header from offset/default headers generated from the same source specification.

Bitfield mistakes are high impact. An incorrect shift or mask for address, VMID, write pointer polling, doorbell, preemption, or indirect-buffer fields would not necessarily fail at compile time; it could produce malformed MMIO writes, broken queue scheduling, incorrect writeback addresses, stuck rings, lost interrupts/doorbells, or GPU hangs.

Aligned address masks require careful field construction. Consumers must shift input values according to whether they are supplying a raw byte address, a dword-aligned address field, or an already-positioned value. Address-low masks that clear low bits make this especially easy to misuse if helper conventions are misunderstood.

Signedness and width are subtle. The masks are suffixed with `L`; on common Linux targets this is fine for 32-bit register values, but code performing shifts, negation, or wider arithmetic should still use the established AMDGPU field helper macros to avoid integer-promotion surprises.

The chunk closes the include guard at line 3002. Any generated append after this line would be outside the guard and would not match the current file structure. Conversely, a missing or duplicated `#endif` would affect all consumers of the header.

## Unresolved Cross-Chunk References

- Lines before 2561 contain the beginning of the header, the include guard, base SDMA0 register masks, and most of the RLC0-RLC5 register families. This chunk starts after `SDMA0_RLC5_CSA_ADDR_LO`, so the complete RLC5 API must be reconstructed from earlier chunks.
- Offset macros such as `mmSDMA0_RLC6_RB_CNTL`, `regSDMA0_RLC6_RB_CNTL`, and base-index definitions are outside this header or outside this chunk.
- Default/reset value macros for the same registers are outside this file and must be consulted to understand reset state.
- Driver control paths that program these fields are outside this chunk; this report cannot identify every call site that writes each RLC6/RLC7 field.
- The generator or source register database for `sdma0_4_2_2_sh_mask.h` is not visible here. If field values need to change, the authoritative edit location may be outside the checked-in generated header.

