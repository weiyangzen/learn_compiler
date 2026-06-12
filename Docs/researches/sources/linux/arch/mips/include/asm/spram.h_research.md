# Research: sources/linux/arch/mips/include/asm/spram.h

## Purpose
This header exposes the architecture hook for configuring MIPS scratchpad RAM (SPRAM) when the feature is enabled.

## Important APIs/Data Structures
The full API is a single function name, `spram_config()`. Under `CONFIG_MIPS_SPRAM` it is declared as an external function; otherwise it compiles to an empty static inline stub.

## Control Flow
Control is entirely compile-time. Feature-enabled builds call a real implementation supplied elsewhere, while feature-disabled builds eliminate the call cost by inlining a no-op.

## Dependencies
The header depends only on the `CONFIG_MIPS_SPRAM` configuration symbol and on a matching out-of-line implementation existing when that symbol is enabled.

## Integration Points
Early CPU or memory initialization code can call `spram_config()` unconditionally and let this header decide whether the call does real work. That makes it a small but useful abstraction boundary around optional SPRAM support.

## Risks
The header itself is straightforward. The main risk is configuration drift: enabling `CONFIG_MIPS_SPRAM` without providing the implementation will fail linkage, while callers must remember that the function may intentionally do nothing on most builds.

## Test/Build Signals
Build signal: successful linkage with a real `spram_config()` when SPRAM is enabled and no unresolved symbol when it is disabled. Runtime signals, where applicable, are correct scratchpad initialization on CPUs that provide the feature.
