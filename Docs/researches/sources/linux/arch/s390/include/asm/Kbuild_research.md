# Research: sources/linux/arch/s390/include/asm/Kbuild

## Purpose
Controls which s390 `asm/` headers are generated during the build and which ones are satisfied by generic kernel headers. It does not provide runtime behavior, but it is essential for a successful architecture header export set.

## Important APIs/Data Structures
- This file is declaration-oriented and mostly contributes build metadata rather than callable APIs.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Its effective dependencies are the build-system generators that produce the `generated-y` headers and the generic header set named by `generic-y`.

## Integration Points
The file integrates with the top-level kernel header export and generated-header pipeline. The `generated-y` list tells the build system to synthesize architecture-specific headers such as `facility-defs.h`, while `generic-y` delegates selected interfaces to the generic kernel copies instead of maintaining s390-only definitions.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Build signal is the content itself: `generated-y` entries imply generator scripts or build steps must succeed before consumers can include those headers, and `generic-y` entries must stay in sync with generic kernel interfaces. There are no runtime tests here; breakage shows up as missing headers or compile/export failures.
