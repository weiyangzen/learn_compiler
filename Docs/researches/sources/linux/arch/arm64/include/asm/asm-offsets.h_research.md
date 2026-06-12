# Research: sources/linux/arch/arm64/include/asm/asm-offsets.h

## Purpose
This header is the arm64 assembler-facing include point for generated structure offsets. It simply forwards to `generated/asm-offsets.h`.

## Important APIs/Data Structures
- Contains a single include: `#include <generated/asm-offsets.h>`.

## Control Flow
- No executable logic.

## Dependencies
- Depends entirely on the generated offsets file produced by the build system.

## Integration Points
- Included by low-level arm64 assembly headers and source files that need structure member offsets or constant values generated from C layouts.
- Forms part of the implicit ABI between C structures and assembly code.

## Risks
- If the generated header is missing or stale, assembly code will miscompile or fail to build.
- Because the file is only a forwarding include, problems are easy to misattribute to consumers rather than generation.

## Test/Build Signals
- Build generation of `generated/asm-offsets.h` is the key signal.
- Any offset mismatch usually manifests as runtime corruption in low-level code, so keeping the generation pipeline healthy is critical.
