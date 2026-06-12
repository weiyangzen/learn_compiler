# Research: sources/linux/arch/nios2/include/uapi/asm/Kbuild

## Purpose
This Kbuild file lists the Nios II UAPI headers that should be exported during `headers_install`, defining the userspace-visible ABI surface for this architecture subset.

## Important APIs/Data Structures
- Exports or generates headers such as `ucontext.h`.

## Control Flow
- Kbuild reads the header export lists top-to-bottom and propagates entries like `ucontext.h` into generated or installed include trees.

## Dependencies
- Header-install behavior depends on the exported names `ucontext.h`.

## Integration Points
- This UAPI file is part of the Nios II userspace ABI surface exported by `sources/linux/arch/nios2/include/uapi/asm/Kbuild`.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- `headers_install` or generated-header steps should expose `ucontext.h`.
