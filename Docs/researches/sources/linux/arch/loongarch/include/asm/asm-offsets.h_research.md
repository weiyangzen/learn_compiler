# Research: sources/linux/arch/loongarch/include/asm/asm-offsets.h

## Purpose
This header is the include-time bridge to the generated LoongArch structure-offset definitions. It gives assembly code a stable include path for offsets emitted by the build.

## Important APIs/Data Structures
Its only substantive content is `#include <generated/asm-offsets.h>`. There are no local structs, functions, or macros beyond the file-level comment.

## Control Flow
There is no runtime flow. Inclusion simply forwards to the generated header after the build has produced it.

## Dependencies
It depends entirely on the generated header existing and being up to date. Any architecture assembly file that includes `asm/asm-offsets.h` therefore depends on the offset-generation step earlier in the build.

## Integration Points
`asmmacro.h` includes this wrapper directly, and many assembly sources in a full LoongArch tree would use the same path. This wrapper keeps generated-file naming hidden behind the stable architecture include name.

## Risks
If the generated file is missing or stale, assembly code compiles against wrong or nonexistent offsets. Since this file is only a wrapper, all meaningful risk comes from the build pipeline around it.

## Test/Build Signals
The direct signal is successful inclusion by assembly-heavy headers and sources such as `asmmacro.h`. Build failures referencing missing `generated/asm-offsets.h` indicate the generation pipeline broke.
