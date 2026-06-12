# Research: sources/linux/arch/sparc/power/hibernate_asm.S

## Purpose
Implements the SPARC64 assembly suspend and resume paths that save architectural state, restore memory pages from the hibernation image, and rebuild register state before returning to C.

## Important APIs/Data Structures
- Exported entry points: `swsusp_arch_suspend()` and `swsusp_arch_resume()`.
- Uses the `saved_context` layout fields such as `SC_REG_CWP`, `SC_REG_PSTATE`, and `SC_REG_G4` plus the linked list headed by `restore_pblist`.

## Control Flow
- Suspend saves register windows, privileged state, and selected globals into `saved_context`, then calls `swsusp_save()`.
- Resume switches to physical ASI access, walks each page-backup entry in `restore_pblist`, copies page contents back to their original physical destinations, and finally restores window, state, and global registers before returning with interrupts raised back to normal.

## Dependencies
- Depends on context offsets from `asm-offsets.h`, low-level TLB flush support, and the `saved_context` definition shared with the C half.

## Integration Points
- This is the architecture-specific execution core behind SPARC64 hibernation resume.

## Risks
- The resume path runs before the normal virtual-memory environment is fully trustworthy, so mistakes in ASI selection, register restoration, or page-copy traversal are catastrophic.
- The code hardcodes the ordering between TLB flush, physical copy, and context restore.

## Test/Build Signals
- Build signal is successful assembly with the shared offset definitions.
- Runtime signal is a complete suspend-resume cycle that restores memory and privileged state correctly.
