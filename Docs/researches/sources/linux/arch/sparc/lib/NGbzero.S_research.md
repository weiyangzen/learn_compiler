# Research: sources/linux/arch/sparc/lib/NGbzero.S

## Purpose
Niagara memset/bzero/clear_user implementation with `%asi` switching and block-initializing stores.

## Important APIs/Data Structures
- Important entry points: `NGmemset`, `NGbzero`, `NGclear_user`, `niagara_patch_bzero`, `NGbzero_from_clear_user`, `NGbzero_pre_loop`, and additional helper labels in the same family.
- Key data items: fill-pattern expansion in `%o1/%o2`, alignment thresholds, and for user clears the exception-table macros that define fault exits.

## Control Flow
The implementation can enter via `NGmemset`, `NGbzero`, or `NGclear_user`. It saves `%asi`, aligns the destination, optionally switches to block-init ASIs for long zeroing loops, emits exception-table guarded stores for user memory, and restores `%asi` before returning.

## Dependencies
Dependencies are `asm/asi.h`. The tuned variants additionally rely on `%asi` block store encodings, `PAGE_SIZE`, and in the user-clear path the kernel's exception-table machinery. Build-visible context: `lib-$(CONFIG_SPARC64) += NGpatch.o NGpage.o NGbzero.o`

## Integration Points
These files back `memset`, `__bzero`, `__clear_user`, page-clear aliases, and `tsb_init` patch targets. Runtime patch files in the same directory decide which implementation becomes the active one.

## Risks
The main risks are incorrect `%asi` restoration, missing membars after block-init stores, and fault accounting bugs in the `__clear_user` style entry points.

## Test/Build Signals
The source is 161 lines long and exposes 11 locally visible symbol(s). Observable implementation traits in the file are fault fixups, ASI-aware memory access, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
