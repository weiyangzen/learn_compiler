# Research: sources/llvm-project/libcxx/include/__system_error/system_error.h

## Purpose

Defines `std::system_error`, the `runtime_error` subclass that carries an `error_code` and formats exception diagnostics for system failures.

## Important APIs and Data Structures

- Types and traits: `system_error`
- Functions/operators/helpers: `system_error`, `~system_error`, `code`, `__throw_system_error`

## Control Flow

Runtime behavior is split between small inline value/category operations in the header and ABI-provided definitions for virtual dispatch, message construction, and exception formatting. Comparisons either use C++20 three-way comparison or pre-C++20 relational operators depending on standard-version gates. Conditional surface: `_LIBCPP___SYSTEM_ERROR_SYSTEM_ERROR_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_HAS_EXCEPTIONS`.

## Dependencies

Direct includes are `<__config>`, `<__system_error/error_category.h>`, `<__system_error/error_code.h>`, `<__verbose_abort>`, `<stdexcept>`, `<string>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SYSTEM_ERROR_SYSTEM_ERROR_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_HAS_EXCEPTIONS`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<system_error>`, thread and filesystem code, synchronization primitives, and any libc++ component that needs to report `errno` or native OS failures through standard error objects.

## Risks

Error-domain identity is pointer/category based, so ABI stability and singleton category identity are critical. Incorrect equivalence logic or errno mapping can silently alter exception and comparison behavior.

## Test and Build Signals

Build signals include `<system_error>` tests across C++03 through C++26 modes, with and without exceptions where applicable. Runtime signals include category singleton identity, errno value mappings, messages, comparisons, hashes, and thrown `system_error::code()` contents.
