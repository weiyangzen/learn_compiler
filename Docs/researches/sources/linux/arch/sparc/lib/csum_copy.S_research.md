# Research: sources/linux/arch/sparc/lib/csum_copy.S

## Purpose
Shared sparc64 checksum-plus-copy core used to instantiate both kernel and user-copy variants.

## Important APIs/Data Structures
- Important entry points: `csum_partial_copy_nocheck`, `FUNC_NAME`
- Key control structures: alignment-fixup labels, unrolled chunk macros, and for the user variants the exception-table fixup macros.
- Implementation features visible in this source: prefetching.

## Control Flow
The shared core combines copy and checksum work in one pass. It optionally realigns the source, copies and accumulates 64-byte chunks with paired loads/stores, folds the running sum, then handles the final halfword/byte tail. The surrounding wrapper files redefine the load/store macros so the same engine becomes a user-read or user-write helper.

## Dependencies
Dependencies are `linux/export.h`. The code is closely tied to the networking checksum ABI and, in the user-copy cases, to the kernel's fault-fixup machinery. Build-visible context: `lib-$(CONFIG_SPARC64) += csum_copy.o csum_copy_from_user.o csum_copy_to_user.o`

## Integration Points
These files implement the checksum primitives used by the networking stack for partial checksums, fast IPv4 header checksums, and combined copy+checksum operations when data crosses kernel/user boundaries.

## Risks
Checksum code is performance-critical and notoriously easy to break with off-by-one tail handling, carry-folding mistakes, or incorrect odd-address byte swapping. The user-copy wrappers add the extra risk of fault returns.

## Test/Build Signals
The source is 315 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are prefetching. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
