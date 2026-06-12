# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cik_int.h

## Purpose

This header defines the CIK interrupt-ring entry layout used by AMDKFD and the interrupt source IDs relevant to CIK KFD event processing.

## Important APIs/Data Structures

- `struct cik_ih_ring_entry` is a four-dword interrupt entry with `source_id`, `data`, `ring_id`, and `reserved`.
- `CIK_INTSRC_CP_END_OF_PIPE` identifies CP end-of-pipe completion events.
- `CIK_INTSRC_CP_BAD_OPCODE` identifies CP bad-opcode hardware exceptions.
- `CIK_INTSRC_SDMA_TRAP` identifies SDMA trap events.
- `CIK_INTSRC_SQ_INTERRUPT_MSG` identifies shader/SQ interrupt messages.
- `CIK_INTSRC_GFX_PAGE_INV_FAULT` and `CIK_INTSRC_GFX_MEM_PROT_FAULT` identify GFX VM fault sources.

## Control Flow

- This header has no executable control flow.
- `cik_event_interrupt.c` casts raw IH dwords to `struct cik_ih_ring_entry` and switches on these source ID constants.

## Dependencies

- Includes `<linux/types.h>` for `uint32_t`.
- The ring-entry bit interpretation is tied to CIK interrupt handler hardware/firmware format.

## Integration Points

- AMDKFD CIK interrupt filtering depends on this structure to decode raw interrupt-ring memory.
- Source ID constants feed event signaling, hardware exception signaling, and VM fault handling decisions.
- The `ring_id` field is used by KFD code to extract VMID and PASID.

## Risks

- Any mismatch between this structure and actual IH entry packing corrupts event decoding.
- Source IDs are numeric constants; incorrect values route events to the wrong KFD path or drop them.
- The header does not document field bit ranges, so consumers must preserve existing extraction conventions.

## Test/Build Signals

- Build signal: CIK interrupt code should compile with this header and Linux integer types.
- Runtime signal: decoded `source_id` values should match observed CP, SDMA, SQ, and VM fault interrupts on CIK hardware.
- Fault signal: VMID/PASID extraction from `ring_id` in the consumer should identify KFD-owned VMIDs.
