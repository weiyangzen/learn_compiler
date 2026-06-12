# Research: sources/llvm-project/libcxx/include/__exception/exception.h

## Purpose
This header defines the base exception hierarchy surface: `std::exception` and `std::bad_exception`, with ABI-specific handling for Windows VCRuntime compatibility.

## Important APIs/Data Structures
On non-VCRuntime platforms it declares exported `exception` and `bad_exception` classes with virtual destructors and `what()`. On VCRuntime with `_HAS_EXCEPTIONS == 0`, it provides ABI-compatible stand-in types using `__std_exception_data`.

## Control Flow
The header includes VCRuntime exception definitions when `_LIBCPP_ABI_VCRUNTIME` is active. It then chooses between using already-provided VCRuntime classes, defining no-exceptions VCRuntime-compatible classes, or defining libc++ exported classes.

## Dependencies
It depends on `<__config>` and optionally `<vcruntime_exception.h>`.

## Integration Points
All standard exception types derive from these base classes. The file is included by higher-level exception headers and error-reporting facilities such as `bad_expected_access`.

## Risks
ABI layout must match the platform standard library on Windows. No-exceptions builds still need these types, so language exception availability cannot remove the class definitions.

## Test/Build Signals
Build coverage should include Itanium-like ABI, VCRuntime with exceptions, VCRuntime without exceptions, virtual dispatch of `what()`, and exported key functions.
