# Research: sources/linux/arch/sparc/lib/Memcpy_utils.S

## Purpose
This file centralizes tiny return/fixup helper stubs used by the newer memcpy engines, especially the ones that need to restore `%asi` or VIS state before reporting partial progress.

## Important APIs/Data Structures
- Core helpers: `__restore_asi_fp`, `__restore_asi`, and a long family of `memcpy_retl_*` labels.
- The helper labels encode specific 'bytes already processed' adjustments directly in their names, for example `memcpy_retl_o2_plus_63_8`.

## Control Flow
There is no main loop here. Each entry adjusts one or more registers to represent how much work completed, optionally performs `VISExitHalf`, restores `%asi` to `ASI_AIUS`, and returns the adjusted progress in `%o0`. The large count of nearly-identical labels is intentional: it keeps hot fault exits branchless in the main copy engines.

## Dependencies
Dependencies are `linux/linkage.h`, `asm/asi.h`, `asm/visasm.h`; the file also depends on the naming contract used by `NG4memcpy.S`, `M7memcpy.S`, and related user-copy wrappers. Build-visible context: `lib-$(CONFIG_SPARC64) += Memcpy_utils.o`

## Integration Points
This object is effectively a shared support library for the tuned copy engines. Other files branch to these labels from exception-table fixups or alignment-tail exits instead of open-coding restore logic.

## Risks
Because the labels are referenced by name from many assembly files, any rename or calling-convention drift here can break several different copy implementations at link time or, worse, during fault recovery.

## Test/Build Signals
The source is 354 lines long and exposes 73 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
