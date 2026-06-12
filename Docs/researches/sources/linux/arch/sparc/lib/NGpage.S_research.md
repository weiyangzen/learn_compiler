# Research: sources/linux/arch/sparc/lib/NGpage.S

## Purpose
This file combines page-oriented memory primitives with a small runtime patch routine so the generic page-copy/page-clear entry points can be redirected to a CPU-family implementation.

## Important APIs/Data Structures
- Visible entry points: `NGclear_page`, `NGclear_user_page`, `niagara_patch_pageops`, `NGcopy_user_page`
- Important data contract: `PAGE_SIZE` drives the loop structure, and the local patch macro rewrites branch instructions in place.

## Control Flow
The copy/clear functions iterate over one page in fixed-size chunks (`64` bytes in the generic file, `128`/`256` byte-style block work in the Niagara file). After the loops, the patch helper computes a branch-always encoding from `OLD` to `NEW`, writes it plus a NOP delay slot into the original entry point, and flushes the modified instruction line.

## Dependencies
Dependencies are `asm/asi.h`, `asm/page.h`. The Niagara variant additionally relies on `%asi` block store semantics and explicit `membar` ordering. Build-visible context: `lib-$(CONFIG_SPARC64) += NGpatch.o NGpage.o NGbzero.o`

## Integration Points
The functions implement `copy_user_page`, `_clear_page`, and `clear_user_page` replacements for a given CPU family, and the embedded patch entry is the hook used to redirect the generic exported symbols at runtime.

## Risks
The page loops are simple, but the patch half is brittle because it hardcodes SPARC branch encoding details and assumes the replacement target is reachable with the chosen branch form.

## Test/Build Signals
The source is 138 lines long and exposes 4 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
