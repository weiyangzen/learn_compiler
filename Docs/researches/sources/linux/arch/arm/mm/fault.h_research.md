# Research: sources/linux/arch/arm/mm/fault.h

## Purpose
- Defines ARM fault-status register bit masks and inline helpers used to classify translation versus permission faults across the ARM abort handlers.

## Important APIs/Data Structures
- Macros such as `FSR_LNX_PF`, `FSR_CM`, `FSR_WRITE`, `FSR_FS_AEA`, `FS_L1_TRANS`, `FS_L2_TRANS`, `FS_L1_PERM`, and `FS_L2_PERM`.
- Inline helpers `fsr_fs`, `is_translation_fault`, and `is_permission_fault`.
- Forward declaration of `struct pt_regs` users in abort handling.

## Control Flow
- This header has no runtime flow; callers pass the raw FSR value to `fsr_fs()` to normalize split bitfields and then use the classification helpers to branch in abort handling.
- The bit definitions abstract differences between old and newer ARM FSR encodings enough for `fault.c` to make policy decisions.

## Dependencies
- Consumed by ARM abort-handling code and FSR table definitions.
- Depends only on architecture register layout conventions rather than external runtime state.

## Integration Points
- Included directly by `fault.c` and any code that needs to interpret ARM abort status values.
- Its helpers determine whether code takes translation-fault recovery paths, permission-fault fatal paths, or execute-fault handling.

## Risks
- Bitfield mistakes here cascade into misclassified faults across the entire architecture.
- The interface is small, so even a one-line change can subtly invert kernel fault policy.

## Test/Build Signals
- Build impact is immediate in any file that consumes the macros.
- Runtime symptoms are wrong SIGSEGV/SIGBUS choices, missed vmalloc recovery, or fatal handling of recoverable aborts.
