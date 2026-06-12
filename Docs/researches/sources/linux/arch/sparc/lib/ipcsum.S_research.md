# Research: sources/linux/arch/sparc/lib/ipcsum.S

## Purpose
Fast IP-header checksum helper for already-linear IPv4 headers.

## Important APIs/Data Structures
- Important entry points: `ip_fast_csum`
- Key control structures: alignment-fixup labels, unrolled chunk macros, and for the user variants the exception-table fixup macros.
- Implementation features visible in this source: mostly straight-line integer/memory operations.

## Control Flow
The helper assumes an IPv4 header laid out as 32-bit words, sums the first few words explicitly, iterates over any remaining header words, folds the carry back into 16 bits, complements the result, and masks it to 16 bits before returning.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`. The code is closely tied to the networking checksum ABI and, in the user-copy cases, to the kernel's fault-fixup machinery. Build-visible context: `lib-$(CONFIG_SPARC64) += mcount.o ipcsum.o hweight.o ffs.o`

## Integration Points
These files implement the checksum primitives used by the networking stack for partial checksums, fast IPv4 header checksums, and combined copy+checksum operations when data crosses kernel/user boundaries.

## Risks
Checksum code is performance-critical and notoriously easy to break with off-by-one tail handling, carry-folding mistakes, or incorrect odd-address byte swapping. The user-copy wrappers add the extra risk of fault returns.

## Test/Build Signals
The source is 36 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
