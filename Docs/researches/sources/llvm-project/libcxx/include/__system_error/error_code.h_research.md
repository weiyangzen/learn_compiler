# Research: sources/llvm-project/libcxx/include/__system_error/error_code.h

## Purpose

Defines `std::error_code`, the concrete value plus category pair used to transport implementation-specific failures through the standard system-error API.

## Important APIs and Data Structures

- Types and traits: `is_error_code_enum`, `error_code`, `hash`
- Variable-template/helper constants: `is_error_code_enum_v`
- Functions/operators/helpers: `make_error_code`, `error_code`, `__val_`, `__cat_`, `system_category`, `assign`, `clear`, `value`, `category`, `default_error_condition`, `message`, `bool`
- Template declarations: `5`

## Control Flow

Runtime behavior is split between small inline value/category operations in the header and ABI-provided definitions for virtual dispatch, message construction, and exception formatting. Comparisons either use C++20 three-way comparison or pre-C++20 relational operators depending on standard-version gates. Conditional surface: `_LIBCPP___SYSTEM_ERROR_ERROR_CODE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER <= 17`, `_LIBCPP_STD_VER <= 17`.

## Dependencies

Direct includes are `<__compare/ordering.h>`, `<__config>`, `<__functional/hash.h>`, `<__functional/unary_function.h>`, `<__system_error/errc.h>`, `<__system_error/error_category.h>`, `<__system_error/error_condition.h>`, `<string>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SYSTEM_ERROR_ERROR_CODE_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `_LIBCPP_STD_VER >= 17`, `_LIBCPP_STD_VER <= 17`, `_LIBCPP_STD_VER <= 17`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<system_error>`, thread and filesystem code, synchronization primitives, and any libc++ component that needs to report `errno` or native OS failures through standard error objects.

## Risks

Error-domain identity is pointer/category based, so ABI stability and singleton category identity are critical. Incorrect equivalence logic or errno mapping can silently alter exception and comparison behavior. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals include `<system_error>` tests across C++03 through C++26 modes, with and without exceptions where applicable. Runtime signals include category singleton identity, errno value mappings, messages, comparisons, hashes, and thrown `system_error::code()` contents.
