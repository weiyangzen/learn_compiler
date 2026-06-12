# Research: sources/linux/arch/sparc/lib/GENpatch.S

## Purpose
This file performs runtime text patching so generic SPARC library entry points jump directly to CPU-specific routines after feature detection.

## Important APIs/Data Structures
- Patch entry points: `generic_patch_copyops`
- Patch macro family: the local `*_DO_PATCH` macro synthesizes a branch-always instruction plus a NOP delay slot.
- Concrete rewrites encoded here: `OLD -> NEW`, `memcpy -> GENmemcpy`, `raw_copy_from_user -> GENcopy_from_user`, `raw_copy_to_user -> GENcopy_to_user`.

## Control Flow
Each patch function resolves the absolute addresses of the old and new symbols, computes the relative branch displacement, writes the new instruction word into the old entry point, stores a NOP into the delay slot, and flushes the modified instruction line. Files with several patch entry points repeat that process for copy, clear, page, or bit-scan helpers.

## Dependencies
The code depends on SPARC branch encoding constants (`BRANCH_ALWAYS`, `NOP`), writable text at patch time, and a caller that invokes the patch routine only when the target CPU model is known. Build-visible context: `lib-$(CONFIG_SPARC64) += GENpatch.o GENpage.o GENbzero.o`

## Integration Points
These files are the glue between generic exported symbols such as `memcpy`, `raw_copy_from_user`, `copy_user_page`, `fls`, or `memset` and the tuned implementation families in neighboring files.

## Risks
Text patching is inherently risky: the instruction encoding math must stay exact, the target must remain within branch range, and the kernel must guarantee the patch is safe with respect to I-cache visibility and concurrent execution.

## Test/Build Signals
The source is 34 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
