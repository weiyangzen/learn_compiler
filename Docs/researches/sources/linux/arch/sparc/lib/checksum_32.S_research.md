# Research: sources/linux/arch/sparc/lib/checksum_32.S

## Purpose
SPARC32 Internet-checksum and checksum+copy implementation.

## Important APIs/Data Structures
- Important entry points: `csum_partial`, `__csum_partial_copy_sparc_generic`, `csum_partial_end_cruft`, `csum_partial_fix_alignment`, `cc_end_cruft`, `cc_dword_align`, and additional helper labels in the same family.
- Key control structures: alignment-fixup labels, unrolled chunk macros, and for the user variants the exception-table fixup macros.
- Implementation features visible in this source: fault fixups.

## Control Flow
The file first fixes alignment, then runs large unrolled chunk loops that accumulate carry-propagating sums, and finally folds remaining bytes in dedicated tail code. The second half of the file layers copy-and-checksum variants on top of the same ideas, with exception-table fixups around loads and stores.

## Dependencies
Dependencies are `linux/export.h`, `asm/errno.h`. The code is closely tied to the networking checksum ABI and, in the user-copy cases, to the kernel's fault-fixup machinery. Build-visible context: No direct object entry in this Makefile; this is expected for headers or preprocessor-included fragments.

## Integration Points
These files implement the checksum primitives used by the networking stack for partial checksums, fast IPv4 header checksums, and combined copy+checksum operations when data crosses kernel/user boundaries.

## Risks
Checksum code is performance-critical and notoriously easy to break with off-by-one tail handling, carry-folding mistakes, or incorrect odd-address byte swapping. The user-copy wrappers add the extra risk of fault returns.

## Test/Build Signals
The source is 457 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are fault fixups. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
