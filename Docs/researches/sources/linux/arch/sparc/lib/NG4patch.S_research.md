# Research: sources/linux/arch/sparc/lib/NG4patch.S

## Purpose
This file performs runtime text patching so generic SPARC library entry points jump directly to CPU-specific routines after feature detection.

## Important APIs/Data Structures
- Patch entry points: `niagara4_patch_fls`, `niagara4_patch_copyops`, `niagara4_patch_bzero`, `niagara4_patch_pageops`
- Patch macro family: the local `*_DO_PATCH` macro synthesizes a branch-always instruction plus a NOP delay slot.
- Concrete rewrites encoded here: `OLD -> NEW`, `memcpy -> NG4memcpy`, `raw_copy_from_user -> NG4copy_from_user`, `raw_copy_to_user -> NG4copy_to_user`, `memset -> NG4memset`, `__bzero -> NG4bzero`, `__clear_user -> NGclear_user`, `tsb_init -> NGtsb_init`, `copy_user_page -> NG4copy_user_page`, `_clear_page -> NG4clear_page`, `clear_user_page -> NG4clear_user_page`, `fls -> NG4fls`, `__fls -> __NG4fls`.

## Control Flow
Each patch function resolves the absolute addresses of the old and new symbols, computes the relative branch displacement, writes the new instruction word into the old entry point, stores a NOP into the delay slot, and flushes the modified instruction line. Files with several patch entry points repeat that process for copy, clear, page, or bit-scan helpers.

## Dependencies
The code depends on SPARC branch encoding constants (`BRANCH_ALWAYS`, `NOP`), writable text at patch time, and a caller that invokes the patch routine only when the target CPU model is known. Build-visible context: `lib-$(CONFIG_SPARC64) +=  NG4patch.o NG4copy_page.o NG4clear_page.o NG4memset.o`

## Integration Points
These files are the glue between generic exported symbols such as `memcpy`, `raw_copy_from_user`, `copy_user_page`, `fls`, or `memset` and the tuned implementation families in neighboring files.

## Risks
Text patching is inherently risky: the instruction encoding math must stay exact, the target must remain within branch range, and the kernel must guarantee the patch is safe with respect to I-cache visibility and concurrent execution.

## Test/Build Signals
The source is 64 lines long and exposes 4 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
