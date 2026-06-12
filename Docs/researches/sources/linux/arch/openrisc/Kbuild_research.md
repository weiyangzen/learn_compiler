# Research: sources/linux/arch/openrisc/Kbuild

## Purpose
This Kbuild file declares which OpenRISC header artifacts are exported or generated, so the architecture include tree stays synchronized with the build system.

## Important APIs/Data Structures
- Kbuild object lists add build products like `lib/`, `kernel/`, `mm/`.

## Control Flow
- Kbuild consumes this file at build time to decide which architecture headers participate in generated include trees.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- This file anchors the OpenRISC architecture's build or configuration surface and coordinates the surrounding include tree and boot subdirectories.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- A successful build should compile or at least schedule objects like `lib/`, `kernel/`, `mm/` from this manifest.
