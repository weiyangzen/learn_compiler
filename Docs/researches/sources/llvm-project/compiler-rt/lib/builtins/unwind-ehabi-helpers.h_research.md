# Research: sources/llvm-project/compiler-rt/lib/builtins/unwind-ehabi-helpers.h

## Purpose
Provides helper declarations and macros for ARM EHABI unwinding support.

## Important APIs/Data Structures
- typedefs: `_Unwind_State`.
- macros: `UNWIND_EHABI_HELPERS_H`, `_URC_OK`, `_URC_FAILURE`, `_US_UNWIND_FRAME_STARTING`, `_US_ACTION_MASK`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `stdint.h`, `unwind.h`.
- conditional compilation: `UNWIND_EHABI_HELPERS_H`, `!defined(__ARM_EABI_UNWINDER__)`, `!defined(_US_UNWIND_FRAME_STARTING)`, `!defined(_US_ACTION_MASK)`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- main risk is losing compatibility with compiler-emitted ABI expectations for this runtime component.

## Test/Build Signals
- source file size observed: 51 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
