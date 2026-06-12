# Research: sources/linux/arch/nios2/lib/Makefile

## Purpose
This Makefile controls which objects are compiled for the local architecture subtree, adding `delay.o`, `memcpy.o`, `memmove.o`, `memset.o` to the build.

## Important APIs/Data Structures
- Kbuild object lists add build products like `delay.o`, `memcpy.o`, `memmove.o`, `memset.o`.

## Control Flow
- Kbuild evaluates the object assignments top-to-bottom and appends `delay.o`, `memcpy.o`, `memmove.o`, `memset.o` when their guards match the active configuration.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- This file backs architecture-specific helper declarations from `sources/linux/arch/nios2/include/asm/string.h` or related generic kernel interfaces.
- The build is controlled by `sources/linux/arch/nios2/lib/Makefile` and linked into the wider Nios II port.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- A successful build should compile or at least schedule objects like `delay.o`, `memcpy.o`, `memmove.o`, `memset.o` from this manifest.
