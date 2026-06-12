# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1b17846b494e_0001: lines 1-2570
- chunk_fcf5ee8285b8_0002: lines 2571-2956

## Synthesized Findings

### chunk_1b17846b494e_0001 lines 1-2570

# Chunk Research: chunk_1b17846b494e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the first large slice of a generated AMD SDMA3 4.2.2 register shift/mask header. It contains the file license, the opening include guard `_sdma3_4_2_2_SH_MASK_HEADER`, an `addressBlock: sdma3_sdma3dec` marker, and 2,123 visible `#define` entries. There are no C functions, structs, enums, inline helpers, or executable statements.

The macro API follows the AMD generated register convention: `REGISTER__FIELD__SHIFT` names a field's low bit position and `REGISTER__FIELD_MASK` names the packed mask for that same field. Consumers combine these constants with matching address macros from `sdma3_4_2_2_offset.h` and AMDGPU register helpers to write or decode hardware MMIO state.

## APIs And Data Defined

The chunk exports field layouts for SDMA3 public, virtual-memory, interrupt, power, microcode, status, performance, and queue-context registers.

Early public and virtualization registers include `SDMA3_UCODE_ADDR`, `SDMA3_UCODE_DATA`, `SDMA3_VM_CNTL`, `SDMA3_VM_CTX_LO/HI`, `SDMA3_ACTIVE_FCN_ID`, `SDMA3_VM_CTX_CNTL`, `SDMA3_VIRT_RESET_REQ`, and `SDMA3_VF_ENABLE`. These describe microcode upload data, VM command context, active VF/PF identity, VF reset requests, and VF enable state.

Register-type bitmap groups `SDMA3_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA3_PUB_REG_TYPE0` through `TYPE3` map many individual SDMA3 registers to one bit each. These are metadata-style fields used to describe which context or public registers exist in a type bucket, including GFX context registers, public status/configuration registers, UTCL1 registers, physical address registers, performance registers, IOV violation logs, and reserved areas.

Global SDMA3 control and observation registers in this range include `SDMA3_MMHUB_CNTL`, `SDMA3_CONTEXT_GROUP_BOUNDARY`, `SDMA3_POWER_CNTL`, `SDMA3_CLK_CTRL`, `SDMA3_CNTL`, `SDMA3_CHICKEN_BITS`, `SDMA3_GB_ADDR_CONFIG`, `SDMA3_GB_ADDR_CONFIG_READ`, `SDMA3_RB_RPTR_FETCH*`, `SDMA3_IB_OFFSET_FETCH`, `SDMA3_PROGRAM`, `SDMA3_STATUS_REG`, `SDMA3_STATUS1_REG`, `SDMA3_STATUS2_REG`, and `SDMA3_STATUS3_REG`. These cover unit IDs, memory power behavior, clock override bits, trap/interrupt/context-switch enables, copy-engine tuning, address geometry, ring and IB fetch offsets, command stream data, idle/full/stall/status bits, and command-operation status.

The chunk also defines controls for burst/page settings, microcode checksum, F32 halt/step/freeze state, scheduling quanta `PHASE0/1/2_QUANTUM`, EDC/ECC configuration and counters, atomic loop/preop registers, UTCL1 retry/watermark/status/invalidate/XNACK/page/timeout registers, relaxed-ordering LUT bits, physical address decode fields, error logging, dummy/public scratch registers, performance monitor/counter fields, credit controls, GPU IOV violation logging, ULV state, and EA double-bit address registers.

Starting at line 1072, the chunk switches into repeated queue context blocks. It fully covers the GFX and PAGE queue blocks and RLC queue blocks 0 through 4, then covers most of RLC5 through `SDMA3_RLC5_MIDCMD_DATA8`; line 2570 is only the `//SDMA3_RLC5_MIDCMD_CNTL` heading. Each queue block repeats the same conceptual register families: ring-buffer control/base/read/write pointers, write-pointer polling control and polling addresses, IB control/base/offset/read pointer/size, skip count, context status, doorbell and doorbell log/offset, watermark, CSA address, IB sub-remaining size, preempt request, dummy register, AQL control, minor pointer update, mid-command data slots 0-8, and mid-command control.

## Control Flow

There is no runtime control flow in this header chunk. The only preprocessor flow visible is the opening include guard. No conditional register variants are selected inside the range.

Typical downstream flow is indirect:

1. A C file includes `sdma3_4_2_2_offset.h` for `mmSDMA3_*` addresses and this header for `SDMA3_*__SHIFT`/`MASK` fields.
2. Driver code builds register values with token-pasting helpers such as `REG_SET_FIELD`, or with explicit mask/shift operations.
3. The values are written to SDMA3 MMIO registers or read back and decoded for diagnostics, queue management, reset, interrupt, and virtualization paths.

For queue contexts, the visible field groups describe state-machine inputs and observations rather than local software branching: enabling an RB/IB, selecting VMID and privilege, polling or capturing doorbells, checking selected/idle/expired/preempted context states, requesting IB preemption, and saving mid-command state for preemption or world switch.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. Its constants describe mutable SDMA3 hardware state.

The public/global register fields affect microcode loading, VM command context, SR-IOV/VF behavior, memory-hub integration, clock and memory power handling, SDMA command execution, ring/IB fetch positions, interrupt enables, atomic completion behavior, UTCL1 translation retry/invalidation/XNACK behavior, error reporting, performance counters, and IOV violation state.

The queue-context field families describe per-queue scheduling and command-processing state for GFX, PAGE, and RLC queues. The repeated RB/IB fields hold command buffer addresses and read/write positions; status fields expose queue progress and preemption readiness; doorbell fields connect CPU/KFD writes to GPU queue wakeup; CSA and mid-command fields support context save/restore and mid-command preemption.

Because all definitions are compile-time constants, the local failure mode is not memory corruption in this file. The practical failure mode is incorrect hardware programming or decoding in consumers if a mask, shift, register name, or repeated queue suffix is wrong.

## Dependencies

Direct exact-header consumers visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`; both include `sdma3/sdma3_4_2_2_offset.h` and `sdma3/sdma3_4_2_2_sh_mask.h`.

The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_offset.h`. This chunk cannot identify absolute MMIO addresses by itself because it defines fields only, not `mmSDMA3_*` address constants or base indexes.

AMDGPU register helper dependencies are outside the chunk. The names are structured for helpers that expect paired `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. Renaming a field or register is therefore an API change even when the numeric value is unchanged.

The visible SDMA3 register families correspond closely to sibling generated headers for SDMA0-SDMA7 and other ASIC generations. Those siblings are useful for pattern comparison, but this file's numeric contract is specific to SDMA3 4.2.2 and must stay aligned with its matching offset header and hardware database.

`amdgpu_amdkfd_arcturus.c` uses SDMA engine/queue address spacing with `mmSDMA3_RLC0_RB_CNTL` to derive per-engine RLC queue offsets. This chunk supplies the fields for the queue registers around those offsets, while the actual address arithmetic comes from the offset header.

## Risks And Invariants

Exact numeric fidelity is the core invariant. A wrong mask or shift can silently set, preserve, or decode an unrelated hardware field.

Macro spelling is part of the API. Token-pasting register helpers and generated register tables depend on exact `SDMA3_*__FIELD__SHIFT` and `SDMA3_*__FIELD_MASK` names.

Repeated queue blocks must stay structurally aligned across GFX, PAGE, and RLC0-RLC5. Copy/paste drift in fields such as `RB_ENABLE`, `RB_SIZE`, `CMD_VMID`, `CONTEXT_STATUS`, `DOORBELL`, `AQL_PACKET_SIZE`, or `MIDCMD_CNTL` would compile but target the wrong semantic bit for one queue family.

Several fields are address or offset fields with alignment encoded in the low-bit shift and mask, such as RB read-pointer writeback addresses, IB base low fields, CSA addresses, and doorbell offsets. Consumers must preserve those alignment constraints and not treat all fields as arbitrary unshifted values.

Full-width masks such as `0xFFFFFFFFL` are common for data, addresses, counters, and dummy registers. Code that assumes every macro represents a narrow bit flag can mis-handle these registers.

Reserved masks are explicitly defined in several groups. Consumers should not write reserved bits casually; preserving hardware-defined reserved behavior is especially relevant for generated ASIC headers.

This file is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, sibling engine headers, and the matching offset header.

## Unresolved Cross-Chunk References

The chunk ends on line 2570 at the `SDMA3_RLC5_MIDCMD_CNTL` comment only. The shift and mask definitions for that register begin on lines 2571-2578, outside this chunk.

The rest of the file after this chunk continues with RLC6 and likely additional RLC queue register blocks, plus the closing include guard. Those later queue instances are needed to assess full per-engine/per-queue symmetry.

The matching `sdma3_4_2_2_offset.h` file is required to map these fields to concrete MMIO addresses and base indexes. This chunk only names bit positions and masks.

The actual SDMA programming, queue load, reset, golden-setting, interrupt, and KFD paths are outside this chunk. The visible macros describe the contract those paths use but do not show when fields are written, which fields are read-only, or what sequencing constraints the hardware requires.


### chunk_fcf5ee8285b8_0002 lines 2571-2956

# Chunk Research: chunk_fcf5ee8285b8_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the closing portion of an AMD SDMA3 ASIC register shift/mask header. It contains C preprocessor constants for SDMA3 RLC queue contexts, specifically the tail of `SDMA3_RLC5_MIDCMD_CNTL`, the full visible `SDMA3_RLC6_*` register-field set, the full visible `SDMA3_RLC7_*` register-field set, and the closing `#endif` for the header guard.

## APIs and Exports

The exported API surface is entirely macro definitions. There are no functions, types, variables, or inline helpers in this chunk. Consumer code includes this header to compose, mask, shift, or decode hardware register values for SDMA3 ring/context programming.

Visible macro families:

- `SDMA3_RLC5_MIDCMD_CNTL__*`: visible only at the end of the RLC5 mid-command control definition, covering `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- `SDMA3_RLC6_RB_*`: ring-buffer control, base, read/write pointer, pointer polling, read-pointer writeback address, and AQL control fields.
- `SDMA3_RLC6_IB_*`: indirect-buffer control, pointer, offset, base, size, and remaining-submission fields.
- `SDMA3_RLC6_CONTEXT_STATUS__*`: context state bits for selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable state.
- `SDMA3_RLC6_DOORBELL*`, `STATUS`, `WATERMARK`, `CSA_ADDR_*`, `PREEMPT`, `DUMMY_REG`, `MINOR_PTR_UPDATE`, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.
- `SDMA3_RLC7_*`: a nearly identical field layout for RLC7, covering the same ring-buffer, indirect-buffer, context status, doorbell, watermark, CSA, preempt, AQL, minor pointer update, and mid-command data/control registers.

Each register field is exported as a pair of macros using the naming convention:

- `REGISTER__FIELD__SHIFT`: bit position for the field.
- `REGISTER__FIELD_MASK`: bit mask for the field value in the register.

## Control Flow

There is no runtime control flow. The preprocessor exposes constants that are later consumed by driver code. The only structural flow in this chunk is the generated register grouping:

1. Complete the RLC5 mid-command control field definitions.
2. Define RLC6 ring-buffer and indirect-buffer programming fields.
3. Define RLC6 status, doorbell, watermark, CSA, preemption, polling, AQL, minor-pointer, and mid-command fields.
4. Repeat the same register-field pattern for RLC7.
5. Close the file's include guard with `#endif`.

The repeated RLC6/RLC7 layout suggests each RLC context has the same hardware register schema with a queue/context index embedded in the macro prefix rather than in a data structure.

## State and Data Model

This chunk models hardware state as fixed bit positions and masks:

- Ring buffer enablement and sizing: `RB_ENABLE`, `RB_SIZE`, `RB_PRIV`, `RB_VMID`.
- Ring address and pointer state: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Pointer writeback/polling state: `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_RPTR_ADDR_*`, `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_*`.
- Indirect buffer state: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_*`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Context execution state: selected/idle/expired/exception/context-switch/preemption status bits.
- Doorbell state: enable/captured bits, doorbell offset, write-pointer update status, and doorbell log fields.
- Flow-control and scheduling fields: read/write watermarks, skip count, CSA address, preempt bit, AQL packet layout, minor pointer update enable, and mid-command data/control registers.

Many address masks imply alignment constraints:

- `*_ADDR_MASK` values ending in `...FCL` pair with shift `0x2`, requiring low two bits clear.
- `IB_BASE_LO__ADDR_MASK` ends in `...E0L` with shift `0x5`, requiring 32-byte alignment.
- `RB_BASE_HI__ADDR_MASK` is `0x00FFFFFFL`, exposing only the low 24 bits of the high address register.

## Dependencies and Integration Points

This chunk depends on the surrounding header for the include guard start and for earlier SDMA3 register definitions. It also depends on companion register-offset headers or tables elsewhere in the AMD DRM tree: these macros only describe field positions and masks, not MMIO addresses.

Likely consumers are AMDGPU SDMA setup, queue initialization, ring management, interrupt/status handling, doorbell programming, preemption, and context-switch paths. Those consumers will combine these masks with register offsets and MMIO access helpers from other headers/source files.

The `L` suffix on masks makes these long integer constants. Consumers should normally operate on 32-bit register values, but the exact type behavior depends on the consuming expressions.

## Risks and Invariants

- Generated-header correctness is critical: a wrong shift or mask silently corrupts hardware register programming.
- RLC6 and RLC7 definitions are highly repetitive. Manual edits risk inconsistent fields between otherwise identical context definitions.
- Address alignment masks must match hardware requirements; using raw addresses without applying the right shift/mask can drop low address bits.
- Multi-bit fields such as `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `CMD_VMID`, exception state, watermarks, AQL packet size, packet step, and `SPLIT_STATE` require callers to shift input values before masking or use existing helper macros from elsewhere.
- The chunk ends with `#endif`, so any chunk merge must preserve that this is the terminal section of the header.

## Unresolved Cross-Chunk References

- The beginning of `SDMA3_RLC5_MIDCMD_CNTL` and the preceding RLC5 register set are outside this chunk.
- The opening include guard and any file-level provenance comments are outside this chunk.
- Register offset/address definitions corresponding to these `*_SHIFT` and `*_MASK` macros are not visible here and must be resolved in other SDMA3 ASIC register headers.
- The actual driver call sites that use `SDMA3_RLC6_*` and `SDMA3_RLC7_*` are outside this header chunk.
- It is not visible from this chunk whether RLC0-RLC5 definitions exactly match the RLC6/RLC7 pattern or whether any earlier contexts carry hardware-specific exceptions.

