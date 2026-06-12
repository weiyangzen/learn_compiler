# Research: sources/llvm-project/compiler-rt/lib/msan/msan_poisoning.cpp

## Purpose
Implements low-level MSan shadow and origin manipulation for poisoning, unpoisoning, memory copying/moving, and origin propagation.

## Important APIs/Data Structures
Key APIs are `GetOriginIfPoisoned`, `SetOriginIfPoisoned`, `CopyOrigin`, `ReverseCopyOrigin`, `MoveOrigin`, `MoveShadowAndOrigin`, `CopyShadowAndOrigin`, `CopyMemory`, `SetShadow`, `SetOrigin`, and `PoisonMemory`. It uses app-to-shadow/origin mapping macros and real `memset`, `memcpy`, and `memmove` intercept declarations.

## Control Flow
Origin copying handles unaligned endpoints at 4-byte origin granularity and optionally chains origins when tracking level is greater than one. `MoveOrigin` chooses reverse origin copying when ranges overlap. Shadow movement copies or moves shadow bytes and then adjusts origins. `SetShadow` clears large zero ranges with remapping/page release logic. `PoisonMemory` marks shadow bytes poisoned and assigns a heap origin unless in a signal handler.

## Dependencies
Depends on interception real-function declarations, MSan origin and thread helpers, sanitizer_common memory/page helpers, and mapping macros from `msan.h`.

## Integration Points
Allocator uses `PoisonMemory`, `SetOrigin`, and copy helpers. Interceptors call `CopyShadowAndOrigin`, `MoveShadowAndOrigin`, and `CopyMemory` for libc operations. Interface functions in `msan_interceptors.cpp` expose poison/unpoison behavior to instrumented code.

## Risks
Origin memory has 4-byte granularity while shadow is byte-granular, so off-by-one and alignment mistakes can misattribute origins. `CopyShadowAndOrigin` notes origin ranges may overlap even when app ranges are copied. Signal-handler paths avoid creating origins to prevent unsafe depot operations.

## Test/Build Signals
MSan tests for memcpy/memmove/memset, origin propagation, partial poisoning, and large unpoisoning ranges exercise this code. Assertion failures can reveal invalid app address assumptions.
