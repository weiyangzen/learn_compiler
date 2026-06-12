# Research: sources/linux/arch/x86/lib/copy_mc_64.S

## Purpose
Provides the 64-bit assembly backends for machine-check-aware copying: a conservative byte/word path and an ERMS-based fast-string path with exception recovery.

## Important APIs/Data Structures
- Implements `copy_mc_fragile` and `copy_mc_enhanced_fast_string`.
- Uses machine-check-safe exception table entries (`EX_TYPE_DEFAULT_MCE_SAFE`) and returns remaining uncopied bytes in `%eax/%rax`.

## Control Flow
- `copy_mc_fragile` aligns the source to 8 bytes, copies leading bytes, then loops over 8-byte loads/stores with separate fixups for source faults and destination faults; destination faults branch into `copy_mc_fragile_handle_tail`.
- `copy_mc_enhanced_fast_string` performs `rep movsb` and relies on `%rcx` after the fault to report bytes remaining.
- On successful completion both routines return zero.

## Dependencies
- Includes linkage support and `asm/asm.h`.
- Calls back into the C helper `copy_mc_fragile_handle_tail` for write-fault tail probing.

## Integration Points
- Backing implementation for the policy code in `copy_mc.c`.
- Used only on non-UML 64-bit x86 builds that enable copy_mc support.

## Risks
- Exception fixups are central to semantics; incorrect fixup targets would misreport copied length or consume poisoned data incorrectly.
- The fragile path’s safety assumptions depend on poison and cacheline behavior described in comments, not just generic memcpy correctness.

## Test/Build Signals
- Built alongside `copy_mc.c` under `CONFIG_ARCH_HAS_COPY_MC`.
- Assembly/link success plus machine-check fault-injection tests are the best validation signals.
