# Research: sources/linux/arch/sh/include/asm/Kbuild

## Purpose
Kbuild export list for `sources/linux/arch/sh/include/asm/Kbuild` that decides which architecture headers are visible to generated include trees and downstream kernel builds.

## Important APIs/Data Structures
- Build variables: `generated-y`, `generic-y`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Dependencies are expressed through Kbuild variable expansion rather than source-level includes.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
