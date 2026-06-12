# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/cpu_model.h

## Purpose
Provides common cpu-model portability macros for compiler-rt CPU feature initialization code.

## Important APIs/Data Structures
Defines bool fallbacks for non-C99-ish contexts, `CONSTRUCTOR_PRIORITY`, and `CONSTRUCTOR_ATTRIBUTE` abstractions over compiler constructor support.

## Control Flow
No runtime control flow; it shapes declarations and initialization attributes used by architecture-specific cpu-model files.

## Dependencies
No external includes. It is included by listed x86, RISC-V, and AArch64 cpu-model sources.

## Integration Points
This header is the shared constructor/init contract for hidden CPU model globals.

## Risks
Constructor priority support varies by compiler and platform. A wrong fallback can make CPU features initialize too late for dispatch users.

## Test/Build Signals
Build signal is successful compilation under GCC, Clang, and MSVC-style configurations. Tests are indirect through architecture cpu-model initialization order.
