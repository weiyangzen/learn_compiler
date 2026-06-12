# Research: sources/linux/arch/sparc/lib/M7memset.S

## Purpose
M7/T7-family memset implementation that also aliases page clear and bzero entry points.

## Important APIs/Data Structures
- Important entry points: `M7clear_page`, `M7clear_user_page`, `M7bzero`, `M7memset`
- Key data items: fill-pattern expansion in `%o1/%o2`, alignment thresholds, and for user clears the exception-table macros that define fault exits.

## Control Flow
The routine preserves the original destination pointer, expands the byte fill pattern to 64 bits, and then dispatches by size. Tiny writes stay byte-based, mid-sized regions align to word or longword boundaries, and large regions align to 64-byte blocks before using BIS-driven loops. `M7clear_page`, `M7clear_user_page`, and `M7bzero` are simple aliases that fall through into the same main body.

## Dependencies
Dependencies are `asm/asi.h`, `asm/page.h`. The tuned variants additionally rely on `%asi` block store encodings, `PAGE_SIZE`, and in the user-clear path the kernel's exception-table machinery. Build-visible context: `lib-$(CONFIG_SPARC64) += M7patch.o M7memset.o`

## Integration Points
These files back `memset`, `__bzero`, `__clear_user`, page-clear aliases, and `tsb_init` patch targets. Runtime patch files in the same directory decide which implementation becomes the active one.

## Risks
The main risks are incorrect `%asi` restoration, missing membars after block-init stores, and fault accounting bugs in the `__clear_user` style entry points.

## Test/Build Signals
The source is 352 lines long and exposes 4 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
