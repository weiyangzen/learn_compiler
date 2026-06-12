# Research: sources/llvm-project/libcxx/test/libcxx/utilities/memory/nodiscard.verify.cpp

## Purpose

This verify diagnostic test covers memory utilities nodiscard diagnostics test; its practical goal is to ensure ignored memory-management return values warn, including removed APIs enabled by macros. The source comments identify this as covering <memory>.

## Important APIs/Data Structures

The central APIs and fixtures are <memory> allocation and temporary-buffer APIs. Local declarations detected in the file include `Alloc`, `HintedAlloc`, `SizedAlloc`, `SelectAlloc`, `test`. The file uses 0 compile-time assertion(s), 0 runtime assertion(s), and 19 verify diagnostic marker(s).

## Control Flow

This is a verify-mode diagnostic test with 19 expected diagnostic marker(s); success depends on compiler diagnostics matching the annotated failures or warnings. Local fixtures such as `Alloc`, `HintedAlloc`, `SizedAlloc`, `SelectAlloc`, `test` drive the edge cases.

## Dependencies

Direct includes are `memory`, `test_macros.h`. Lit metadata present in the file includes `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_RAW_STORAGE_ITERATOR`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_TEMPORARY_BUFFER`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.

## Integration Points

The file lives in libc++ implementation-detail tests, so it may exercise private `std::__...` APIs and ABI switches in addition to standard surface behavior. It connects the tested behavior to public headers such as `memory`.

## Risks

Diagnostic wording and availability can vary by compiler, so the expected-error and expected-warning annotations must stay synchronized with Clang verify behavior.

## Test/Build Signals

Additional compile flags are `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_RAW_STORAGE_ITERATOR`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_TEMPORARY_BUFFER`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Passing signal is a successful verify run with all 19 expected diagnostic marker(s) matched and no unexpected diagnostics.
