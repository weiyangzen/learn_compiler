# Research: sources/linux/arch/powerpc/include/asm/asm-offsets.h

## Purpose
Thin include wrapper that exposes the generated PowerPC assembly offset constants. It exists so assembly users can include a stable architecture path while the real content is produced by the build.

## Important APIs/Data Structures
Its only API surface is `#include <generated/asm-offsets.h>`, which pulls in offsets and sizes for assembly code.

## Control Flow
There is no local logic; the build must generate `generated/asm-offsets.h` before any dependent assembly is compiled.

## Dependencies
Depends entirely on the build step that creates generated asm offsets from C structure layouts. All low-level assembly code that references task, stack, or register offsets indirectly depends on this file.

## Integration Points
Acts as the include-path anchor between PowerPC assembly sources and the generic generated-offsets infrastructure. It keeps arch sources independent from the exact generated header location.

## Risks
If the generated header is missing or stale, assembly will either fail to build or use wrong structure offsets. The wrapper itself is trivial; the real risk is build-order correctness.

## Test/Build Signals
Build signal is presence of `generated/asm-offsets.h` and successful compilation of assembly sources that include this wrapper. There is no standalone runtime behavior.
