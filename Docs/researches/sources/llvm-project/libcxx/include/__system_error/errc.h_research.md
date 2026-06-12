# Research: sources/llvm-project/libcxx/include/__system_error/errc.h

## Purpose

Defines the standard `std::errc` portable error enumeration by mapping C/POSIX errno macro names into strongly typed libc++ error-condition constants.

## Important APIs and Data Structures

- Types and traits: `errc`
- Macros/constants: `_LIBCPP_SUPPRESS_DEPRECATED_ERRC_PUSH`, `_LIBCPP_SUPPRESS_DEPRECATED_ERRC_POP`, `_LIBCPP_SUPPRESS_DEPRECATED_ERRC_PUSH`, `_LIBCPP_SUPPRESS_DEPRECATED_ERRC_POP`

## Control Flow

Runtime behavior is split between small inline value/category operations in the header and ABI-provided definitions for virtual dispatch, message construction, and exception formatting. Comparisons either use C++20 three-way comparison or pre-C++20 relational operators depending on standard-version gates. Conditional surface: `_LIBCPP___ERRC`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `defined(_LIBCPP_COMPILER_CLANG_BASED)`, `ENODATA`, `ENOSR`, `ENOSTR`, `ETIME`.

## Dependencies

Direct includes are `<__config>`, `<cerrno>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___ERRC`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `defined(_LIBCPP_COMPILER_CLANG_BASED)`, `ENODATA`, `ENOSR`, `ENOSTR`, `ETIME`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<system_error>`, thread and filesystem code, synchronization primitives, and any libc++ component that needs to report `errno` or native OS failures through standard error objects.

## Risks

Error-domain identity is pointer/category based, so ABI stability and singleton category identity are critical. Incorrect equivalence logic or errno mapping can silently alter exception and comparison behavior.

## Test and Build Signals

Build signals include `<system_error>` tests across C++03 through C++26 modes, with and without exceptions where applicable. Runtime signals include category singleton identity, errno value mappings, messages, comparisons, hashes, and thrown `system_error::code()` contents.
