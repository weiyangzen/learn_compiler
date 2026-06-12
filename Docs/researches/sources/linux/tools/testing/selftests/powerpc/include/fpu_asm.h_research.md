# Research: sources/linux/tools/testing/selftests/powerpc/include/fpu_asm.h

## Purpose
Defines assembly helpers for saving, restoring, loading, and storing floating-point register state in PowerPC tests.

## Important APIs/Data Structures
Provides `PUSH_FPU`, `POP_FPU`, and function entries `load_fpu`/`store_fpu` built on `basic_asm.h` stack macros.

## Control Flow
Macros expand around test assembly to preserve FPU state; helper functions move FPU register values to or from caller-provided memory.

## Dependencies
Depends on `basic_asm.h` and PowerPC FPU instruction support.

## Integration Points
Used by tests that need deterministic FPU state setup or validation across signals, context switches, or transactional-memory paths.

## Risks
Stack sizing must match saved register footprint. Running on systems without usable FPU support would break consumers.

## Test/Build Signals
Assembly consumers compiling and preserving expected FPU values are the build/runtime signals.
