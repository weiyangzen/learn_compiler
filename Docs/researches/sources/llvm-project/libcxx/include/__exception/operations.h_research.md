# Research: sources/llvm-project/libcxx/include/__exception/operations.h

## Purpose
This header declares the standard exception operation functions and handler types used by `<exception>`.

## Important APIs/Data Structures
It declares `terminate_handler`, `set_terminate`, `get_terminate`, `uncaught_exceptions`, `current_exception`, and `rethrow_exception`. For older standards or compatibility/library builds it also declares removed `unexpected_handler`, `set_unexpected`, `get_unexpected`, and `unexpected`. `uncaught_exception` is available through C++17 or an opt-in macro.

## Control Flow
All behavior is declaration-only. Preprocessor gates expose removed APIs depending on `_LIBCPP_STD_VER`, compatibility macros, or library-building mode.

## Dependencies
It depends on `<__config>` and forward-declares `exception_ptr`.

## Integration Points
`exception_ptr.h`, `nested_exception.h`, and public `<exception>` use these declarations to connect inline code to exported runtime implementations.

## Risks
The compatibility gates must match standard version rules. Removing declarations too aggressively breaks legacy code and library internals; exposing them too broadly can conflict with newer standard expectations.

## Test/Build Signals
Build tests should check API presence by language standard, compatibility macros for removed functions, deprecation of `uncaught_exception`, and linkage to exported ABI symbols.
