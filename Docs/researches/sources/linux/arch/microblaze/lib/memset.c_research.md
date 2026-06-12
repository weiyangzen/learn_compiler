# Research: sources/linux/arch/microblaze/lib/memset.c

## Purpose
Implements the MicroBlaze `memset` routine in C.

## Important APIs/Data Structures
Defines `void *memset(void *v_src, int c, __kernel_size_t n)` and builds replicated word patterns for bulk stores.

## Control Flow
The implementation handles initial byte alignment, expands the byte value into a machine word, stores word-sized chunks while possible, then cleans up remaining tail bytes.

## Dependencies
Depends on generic compiler/string headers and exports `memset`.

## Integration Points
Always included by `lib/Makefile` and used broadly across the kernel.

## Risks
As a fundamental primitive, any bug is pervasive. The bulk-store logic must preserve byte replication across endianness and word size.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL(memset)`.
