# Research: sources/llvm-project/libcxx/include/__system_error/error_category.h

## Purpose

Defines the polymorphic `std::error_category` abstraction used to name error domains, produce messages, and decide equivalence between `error_code` and `error_condition` values.

## Important APIs and Data Structures

- Types and traits: `error_condition`, `error_code`, `__do_message`, `error_category`
- Functions/operators/helpers: `~error_category`, `error_category`, `name`, `default_error_condition`, `equivalent`, `message`, `generic_category`, `system_category`

## Control Flow

Runtime behavior is split between small inline value/category operations in the header and ABI-provided definitions for virtual dispatch, message construction, and exception formatting. Comparisons either use C++20 three-way comparison or pre-C++20 relational operators depending on standard-version gates. Conditional surface: `_LIBCPP___SYSTEM_ERROR_ERROR_CATEGORY_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `defined(_LIBCPP_ERROR_CATEGORY_DEFINE_LEGACY_INLINE_FUNCTIONS)`, `_LIBCPP_STD_VER >= 20`.

## Dependencies

Direct includes are `<__compare/ordering.h>`, `<__config>`, `<string>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SYSTEM_ERROR_ERROR_CATEGORY_H`, `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`, `defined(_LIBCPP_ERROR_CATEGORY_DEFINE_LEGACY_INLINE_FUNCTIONS)`, `_LIBCPP_STD_VER >= 20`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by `<system_error>`, thread and filesystem code, synchronization primitives, and any libc++ component that needs to report `errno` or native OS failures through standard error objects.

## Risks

Error-domain identity is pointer/category based, so ABI stability and singleton category identity are critical. Incorrect equivalence logic or errno mapping can silently alter exception and comparison behavior. Standard-version gates must preserve the public API expected in each C++ dialect.

## Test and Build Signals

Build signals include `<system_error>` tests across C++03 through C++26 modes, with and without exceptions where applicable. Runtime signals include category singleton identity, errno value mappings, messages, comparisons, hashes, and thrown `system_error::code()` contents.
