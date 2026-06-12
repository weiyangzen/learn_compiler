# Research: sources/linux/arch/sparc/lib/bzero.S

## Purpose
Generic SPARC64 memset, bzero, and `__clear_user` fallback implementation.

## Important APIs/Data Structures
- Important entry points: `__bzero`, `memset`, `__clear_user`, `__bzero_tiny`, `__bzero_done`, `__clear_user_tiny`, and additional helper labels in the same family.
- Key data items: fill-pattern expansion in `%o1/%o2`, alignment thresholds, and for user clears the exception-table macros that define fault exits.

## Control Flow
The generic implementation expands the fill byte, aligns the destination first to 4 and then 8 bytes, uses prefetch plus `stx` loops for larger spans, and provides a parallel `__clear_user` body whose stores are guarded by exception-table fixups.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`. The tuned variants additionally rely on `%asi` block store encodings, `PAGE_SIZE`, and in the user-clear path the kernel's exception-table machinery. Build-visible context: `lib-$(CONFIG_SPARC64) += copy_page.o clear_page.o bzero.o`; `lib-$(CONFIG_SPARC64) += NGpatch.o NGpage.o NGbzero.o`; `lib-$(CONFIG_SPARC64) += GENpatch.o GENpage.o GENbzero.o`

## Integration Points
These files back `memset`, `__bzero`, `__clear_user`, page-clear aliases, and `tsb_init` patch targets. Runtime patch files in the same directory decide which implementation becomes the active one.

## Risks
The main risks are incorrect `%asi` restoration, missing membars after block-init stores, and fault accounting bugs in the `__clear_user` style entry points.

## Test/Build Signals
The source is 150 lines long and exposes 3 locally visible symbol(s). Observable implementation traits in the file are fault fixups, ASI-aware memory access, prefetching. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
