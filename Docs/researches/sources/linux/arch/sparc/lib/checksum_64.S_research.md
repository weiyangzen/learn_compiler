# Research: sources/linux/arch/sparc/lib/checksum_64.S

## Purpose
SPARC64 `csum_partial` implementation optimized around 64-bit accumulation and folding.

## Important APIs/Data Structures
- Important entry points: `csum_partial`, `csum_partial_fix_alignment`, `csum_partial_post_align`, `csum_partial_end_cruft`, `csum_partial_finish`
- Key control structures: alignment-fixup labels, unrolled chunk macros, and for the user variants the exception-table fixup macros.
- Implementation features visible in this source: prefetching.

## Control Flow
The function optionally consumes one byte and one halfword to reach 32-bit alignment, processes 64-byte blocks by accumulating 32-bit words into a 64-bit running sum, folds 64->32->16 bits, handles any trailing halfword/byte, byte-swaps if the original buffer started on an odd address, and finally merges the result into the incoming partial sum.

## Dependencies
Dependencies are `linux/export.h`. The code is closely tied to the networking checksum ABI and, in the user-copy cases, to the kernel's fault-fixup machinery. Build-visible context: No direct object entry in this Makefile; this is expected for headers or preprocessor-included fragments.

## Integration Points
These files implement the checksum primitives used by the networking stack for partial checksums, fast IPv4 header checksums, and combined copy+checksum operations when data crosses kernel/user boundaries.

## Risks
Checksum code is performance-critical and notoriously easy to break with off-by-one tail handling, carry-folding mistakes, or incorrect odd-address byte swapping. The user-copy wrappers add the extra risk of fault returns.

## Test/Build Signals
The source is 177 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are prefetching. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
