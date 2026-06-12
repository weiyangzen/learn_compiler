# Research: sources/linux/arch/microblaze/lib/memcpy.c

## Purpose
Provides the C fallback implementation of `memcpy` when optimized assembly copying is disabled.

## Important APIs/Data Structures
Defines `void *memcpy(void *v_dst, const void *v_src, __kernel_size_t c)`. The implementation uses word-sized copying, alignment checks, and tail-byte cleanup.

## Control Flow
The function first detects small or misaligned cases, otherwise aligns the destination, copies bulk data in word-sized chunks, may use loop unrolling for larger transfers, and finishes any tail bytes one by one.

## Dependencies
Depends on generic string/compiler types and exports `memcpy`.

## Integration Points
Selected by `lib/Makefile` when `CONFIG_OPT_LIB_ASM` is off. Re-exported in `microblaze_ksyms.c`.

## Risks
Although simpler than the assembly version, it still relies on alignment-sensitive word copies and can affect the whole kernel if incorrect.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL(memcpy)` and selection by the lib makefile.
