# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/vdso.h

## Purpose
This header defines the generic Linux vDSO symbol access layer. It wraps architecture-specific symbol names with a lazily initialized global cache and typed function-pointer adapters.

## Important APIs/Data Structures
Important APIs/data structures are `vdso::Symbol`, `Symbol::VDSOArray`, `Symbol::COUNT`, `TypedSymbol<sym>`, `CallOnceFlag`, and architecture-provided `VDSOSymType<sym>`.

## Control Flow
Control flow checks symbol validity and name availability, initializes the global cache exactly once with `callonce`, then returns cached function addresses. `TypedSymbol` bit-casts cached pointers to the correct function type before invocation.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/CPP/array.h", "src/__support/common.h", "src/__support/macros/attributes.h", "src/__support/macros/properties/architectures.h", "src/__support/threads/callonce.h".

## Integration Points
Integration point is Linux time, random, CPU, and architecture-specific fast paths that can call vDSO functions when the kernel exposes them.

## Risks
Risks: cached addresses must match the typed dispatcher signatures; missing symbol names return null; callonce correctness is required for thread-safe first use.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
