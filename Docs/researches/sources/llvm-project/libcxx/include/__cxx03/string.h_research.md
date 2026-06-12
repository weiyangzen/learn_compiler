# Research: sources/llvm-project/libcxx/include/__cxx03/string.h

## Purpose
This header wraps the C `<string.h>` for libc++ C++03 mode and supplies const-correct C++ overloads for string and memory search functions when the platform C library lacks them.

## Important APIs/Data Structures
The synopsis covers classic C string and memory operations. The active C++ additions are inline preferred overloads for `strchr`, `strpbrk`, `strrchr`, `memchr`, and `strstr`, each with const and non-const signatures returning appropriately qualified pointers.

## Control Flow
After the include guard and config include, the header includes the next system `<string.h>`. It detects whether the platform already has ISO C++ conforming overloads using `_LIBCPP_STRING_H_HAS_CONST_OVERLOADS`. If not, and `_LIBCPP_PREFERRED_OVERLOAD` is available, it defines wrappers around compiler builtins in `extern "C++"`.

## Dependencies
It depends on `<__cxx03/__config>`, system `<string.h>`, `size_t`, and compiler builtins for the affected search functions.

## Integration Points
The overloads affect all C++ code including this compatibility header, especially overload resolution for const string literals and mutable buffers.

## Risks
Incorrect platform detection can duplicate declarations or leave non-const-correct prototypes visible. Builtin use assumes compiler support matching libc semantics.

## Test/Build Signals
Tests should assert return types for const and non-const calls, compile on glibc/MSVCRT-like platforms, and verify no duplicate prototype diagnostics.
