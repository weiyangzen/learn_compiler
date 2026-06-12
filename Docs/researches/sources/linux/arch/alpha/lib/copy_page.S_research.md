# Research: sources/linux/arch/alpha/lib/copy_page.S

## Purpose
Implements the generic Alpha `copy_page` primitive as a fully unrolled aligned page copy loop.

## Important APIs/Data Structures
- Exported symbol: `copy_page`.
- Uses a 128-iteration loop over 64-byte chunks with eight loads followed by eight stores.

## Control Flow
The routine loads eight quadwords from the source pointer in `$17`, stores them to the destination in `$16`, advances both pointers by 64 bytes, decrements the loop counter, and repeats until the whole page is copied.

## Dependencies
- Linux export support.
- Alpha calling convention for source/destination argument registers.

## Integration Points
- Used by page-copy paths in MM when EV6-tuned `copy_page` is not selected by the Alpha lib Makefile.

## Risks
- This function assumes page-aligned/full-page callers; misuse would still copy raw memory without safety checks.
- Any bug affects fundamental page-copy operations and would be catastrophic.

## Test/Build Signals
- Build exports `copy_page`.
- Runtime signals are correct page duplication in copy-on-write and page migration users.
