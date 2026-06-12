# Research: sources/llvm-project/libunwind/include/unwind_itanium.h

## Purpose
This header defines the Itanium C++ ABI-specific unwind exception object, personality function signature, and core Level 1 unwind declarations.

## Important APIs/Data Structures
It defines `_Unwind_Exception_Class`, `_Unwind_Exception`, and `_Unwind_Personality_Fn`. Declared functions include `_Unwind_RaiseException` or `_Unwind_SjLj_RaiseException`, `_Unwind_Resume` or `_Unwind_SjLj_Resume`, `_Unwind_DeleteException`, `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetIP`, and `_Unwind_SetIP`.

## Control Flow
Preprocessor branches adjust private exception fields for SEH versus normal/SJLJ modes and add explicit padding for 32-bit pointer targets. SJLJ builds receive alternate raise/resume declarations.

## Dependencies
The header expects `_Unwind_Reason_Code`, `_Unwind_Action`, `uintptr_t`, and `uint64_t` to be available from `unwind.h` and standard includes.

## Integration Points
`unwind.h` includes this header for non-ARM-EHABI targets. C++ runtimes and personalities use this ABI contract for exception propagation.

## Risks
The exception object alignment, size, and private field layout are ABI-critical. SEH and 32-bit padding branches must remain synchronized with implementations and external ABI expectations.

## Test/Build Signals
C++ exception propagation tests on Itanium ABI targets, SJLJ tests, and SEH-compatible builds validate these declarations.
