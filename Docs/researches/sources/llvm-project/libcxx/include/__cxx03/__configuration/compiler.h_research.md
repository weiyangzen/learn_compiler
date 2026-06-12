# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/compiler.h

## Purpose
`compiler.h` detects the active compiler family/version and warns when it is below libc++'s supported minimum.

## Important APIs/Data Structures
It defines `_LIBCPP_COMPILER_CLANG_BASED`, `_LIBCPP_APPLE_CLANG_VER`, `_LIBCPP_CLANG_VER`, and `_LIBCPP_GCC_VER` as appropriate.

## Control Flow
Preprocessor checks identify AppleClang, upstream Clang, or GCC. In C++ mode, version checks emit warnings for compiler versions older than the supported minimums.

## Dependencies
It depends on `config_site_shim.h` and compiler predefined macros such as `__clang__`, `__apple_build_version__`, and `__GNUC__`.

## Integration Points
Other configuration headers and feature gates use these compiler macros to select attributes, builtins, ABI behavior, and availability support.

## Risks
Compiler detection order matters because Clang also defines GCC compatibility macros. Minimum-version warnings must be updated with LLVM release policy and should not break non-C++ preprocessing.

## Test/Build Signals
Build signals include expected macro definitions under Clang, AppleClang, and GCC. Configuration tests should verify unsupported compiler warnings and downstream feature gates.
