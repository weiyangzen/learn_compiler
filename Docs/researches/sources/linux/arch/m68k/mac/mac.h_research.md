# Research: sources/linux/arch/m68k/mac/mac.h

## Purpose
This header is the small internal interface contract shared by the m68k Macintosh support files in this directory.

## Important APIs/Data Structures
The file forward-declares `struct rtc_time` and prototypes the cross-file entry points used during platform setup: `baboon_init()`, `iop_init()`, `mac_hwclk()`, `mac_mksound()`, `oss_init()`, `psc_init()`, `via_init()`, and `via_init_clock()`. It does not define its own data structures beyond the forward declaration.

## Control Flow
There is no executable control flow. The header’s effect is to make initialization order in `config.c` and callback wiring in other Mac files explicit at compile time by declaring the local subsystem entry points.

## Dependencies
The file depends on the implementation files in the same directory to provide matching function definitions. It also assumes the kernel’s `struct rtc_time` will be fully declared in users of `mac_hwclk()`.

## Integration Points
`config.c` includes this header and uses most of its prototypes to call subsystem init routines and assign machine callbacks. `misc.c` and `macboing.c` surface callbacks through the same shared declarations.

## Risks
The header is intentionally minimal, so missing prototypes for newer local entry points would fall back to implicit assumptions only if build settings allowed it. Its main risk is drift between declarations and definitions, especially for `mac_hwclk()` or other callbacks wired into `machdep`.

## Test/Build Signals
Build signal: successful compilation of the Mac directory without prototype mismatches. Because the file is purely declarative, the main validation is that all cross-file calls resolve cleanly and type-check correctly.
