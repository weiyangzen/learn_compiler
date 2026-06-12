# Research: sources/linux/include/linux/kmsan_types.h

## Purpose
This header defines minimal KMSAN state structures embedded in existing kernel objects without requiring the full KMSAN API.

## Important APIs/Data Structures
`struct kmsan_context_state` contains TLS buffers for parameter shadow, return-value shadow, varargs shadow/origin, varargs overflow size, parameter origins, and return-value origin. `struct kmsan_ctx` wraps context state with `kmsan_in_runtime` and recursion `depth`.

## Control Flow
Instrumented code and KMSAN runtime use these fields to track shadow/origin metadata across function calls, returns, varargs handling, and runtime recursion boundaries.

## Dependencies
It depends on Linux fixed-width types and constants defined by the LLVM MSan instrumentation pass. The internal size macros are undefined after struct declarations to avoid leaking them.

## Integration Points
These types are embedded into task or sanitizer context structures and are consumed by compiler-generated instrumentation and KMSAN runtime code.

## Risks
The buffer sizes must match compiler instrumentation assumptions. Layout changes can desynchronize runtime and generated code. Excessive nesting or incorrect `kmsan_in_runtime` handling can cause recursion or missed reports.

## Test/Build Signals
KMSAN compiler/runtime builds should validate struct layout, varargs propagation, return-value tracking, and recursion-depth behavior.
