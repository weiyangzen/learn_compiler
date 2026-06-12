# Research: sources/linux/drivers/accel/habanalabs/include/common/qman_if.h

## Purpose
This header defines the shared software/hardware contract for Habanalabs queue-manager descriptor and completion-queue entries. It gives the compact in-memory layouts and bitfield constants that command-submission code uses to build primary-queue descriptors and parse completion records.

## Important APIs/data structures
- `struct hl_bd`: primary-queue buffer descriptor with little-endian fields `ptr`, `len`, and `ctl`.
- `HL_BD_SIZE`: size constant for queue allocation and descriptor stepping.
- `BD_CTL_REPEAT_VALID_SHIFT` / `BD_CTL_REPEAT_VALID_MASK`: software-owned control bit indicating whether the descriptor repeat count should be interpreted by the command processor.
- `BD_CTL_SHADOW_INDEX_SHIFT` / `BD_CTL_SHADOW_INDEX_MASK`: 12-bit software shadow index embedded in the descriptor control word.
- `BD_CTL_COMP_OFFSET_SHIFT` / `BD_CTL_COMP_OFFSET_MASK`: hardware completion offset field inside the same control word.
- `BD_CTL_COMP_DATA_SHIFT` / `BD_CTL_COMP_DATA_MASK`: hardware completion payload field inside the descriptor control word.
- `struct hl_cq_entry`: single 32-bit completion-queue entry.
- `HL_CQ_ENTRY_SIZE`: size constant for CQ ring arithmetic.
- `CQ_ENTRY_READY_*`, `CQ_ENTRY_SHADOW_INDEX_VALID_*`, and `CQ_ENTRY_SHADOW_INDEX_*`: completion-entry flags and shadow-index extraction helpers.

## Control flow
- This file contains no executable control flow; its role is to define the binary layout consumed by runtime queue-management code.
- Producers build `struct hl_bd` entries, fill `ptr`/`len`, and compose `ctl` using the shift/mask constants.
- Hardware or low-level firmware writes `struct hl_cq_entry` values back into completion queues.
- Consumers test `CQ_ENTRY_READY_MASK` to determine whether a CQ slot is valid, then optionally extract a returned shadow index when `CQ_ENTRY_SHADOW_INDEX_VALID_MASK` is set.

## Dependencies
- Includes `<linux/types.h>` for kernel integer and little-endian storage types such as `__le64` and `__le32`.
- Has no dependency on ASIC-specific register headers; it is intentionally common across queue-manager implementations.

## Integration points
- Included by queue-manager, command-submission, and possibly firmware-interface code that needs to construct descriptors or decode CQ entries.
- The shared `BD_CTL_SHADOW_INDEX_*` definitions are explicitly reused by the CQ entry macros, showing that submission tracking and completion tracking are intentionally aligned.
- Any hardware block exposing Habanalabs QMAN semantics will depend on this header's layouts remaining stable.

## Risks
- This header encodes an ABI-like structure contract. Reordering fields, changing endianness annotations, or altering masks would break descriptor interpretation across the driver/hardware boundary.
- The `ctl` word is split between software-owned and hardware-owned meanings. Callers must avoid overlapping bit programming or they can corrupt completion semantics.
- Because the layout is compact and untyped at the bitfield level, misuse is easy if code forgets to shift/mask before writing or reading fields.

## Test/build signals
- Build-time signals are mainly type-level: any incompatible change to `struct hl_bd` or `struct hl_cq_entry` will ripple into size assumptions and packing-sensitive code.
- Runtime validation typically comes from successful command submission and completion handling: malformed descriptors would produce queue-manager failures, timeouts, or incorrect shadow-index tracking.
- The explicit `HL_BD_SIZE` and `HL_CQ_ENTRY_SIZE` constants suggest consumers likely use these for ring stepping; mismatches would show up quickly in queue wrap or alignment bugs.
