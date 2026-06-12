# Research: sources/linux/arch/parisc/kernel/vdso32/vdso32.lds.S

## Purpose
This linker-script template controls section placement, exported symbols, and discarded content for the final PARISC image built from this directory.

## Important APIs/Data Structures
- Assembly-visible labels: `_start`, `.text`, `global`.
- Important build directives: `OUTPUT_ARCH(hppa)`; `ENTRY(_start)`; `SECTIONS`; `. = VDSO_LBASE + SIZEOF_HEADERS;`; `. = ALIGN (16);`; `PROVIDE (__etext = .);`; `PROVIDE (_etext = .);`; `PROVIDE (etext = .);`.

## Control Flow
There is no runtime control flow here; the linker evaluates the script to place input sections, define linker-visible symbols, and discard or export the right subsets of the image.

## Dependencies
- Direct header dependencies include `<asm/vdso.h>`, `<asm/page.h>`.
- Depends on linker-provided section inputs plus any constants included from asm headers at preprocess time.

## Integration Points
- Shapes the final binary layout consumed later by boot code, unwind code, or vDSO mapping code.

## Risks
- Small section-order or export-list changes can turn into boot failures, wrong unwind ranges, or broken user-visible ABI.

## Test/Build Signals
- Build signal comes from successful generation or linkage of the declared targets and rules in this file.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
