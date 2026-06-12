# Research: sources/llvm-project/libunwind/include/unwind.h

## Purpose
This header exposes the C++ ABI Level 1 unwind API, selecting either ARM EHABI or Itanium-style declarations and adding common extensions.

## Important APIs/Data Structures
It defines `_Unwind_Reason_Code`, `_Unwind_Action`, opaque `_Unwind_Context`, `_Unwind_Stop_Fn`, forced unwind APIs, SJLJ registration APIs, resume/rethrow APIs, `_Unwind_Backtrace`, `_Unwind_GetCFA`, `_Unwind_GetIPInfo`, frame registration APIs, FDE lookup structures, and SEH personality wrapper declarations.

## Control Flow
Preprocessor logic includes `unwind_arm_ehabi.h` when `_LIBUNWIND_ARM_EHABI` is set, otherwise `unwind_itanium.h`. It switches function names for SJLJ builds and marks some legacy frame APIs unavailable on Apple.

## Dependencies
The header includes `__libunwind_config.h`, standard integer/size headers, optional Windows headers for SEH, and the selected ABI-specific unwind header.

## Integration Points
C++ exception runtimes and language personality functions include this header to interact with libunwind. Implementation files provide the declared Level 1 and extension functions.

## Risks
ABI compatibility is critical. ARM EHABI and Itanium paths have different exception object layouts and personality signatures, so target detection must be correct. Unavailable annotations are platform-specific and affect source compatibility.

## Test/Build Signals
C++ exception tests, forced unwinding, backtrace, SJLJ, ARM EHABI, and SEH tests validate this header's declarations against implementations.
