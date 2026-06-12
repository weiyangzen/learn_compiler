# Research: sources/llvm-project/libcxx/test/libcxx/utilities/utility/mem.res/pmr.availability.verify.cpp

## Purpose

This verify diagnostic test covers PMR availability diagnostics test; its practical goal is to verify PMR APIs are unavailable when deployment availability is missing.

## Important APIs/Data Structures

The central APIs and fixtures are std::pmr vocabulary aliases and memory resources. Local declarations detected in the file include `f`. The file uses 0 compile-time assertion(s), 0 runtime assertion(s), and 33 verify diagnostic marker(s).

## Control Flow

This is a verify-mode diagnostic test with 33 expected diagnostic marker(s); success depends on compiler diagnostics matching the annotated failures or warnings. Local fixtures such as `f` drive the edge cases.

## Dependencies

Direct includes are `deque`, `forward_list`, `list`, `map`, `memory_resource`, `regex`, `set`, `string`, `unordered_map`, `unordered_set`. Lit metadata present in the file includes `UNSUPPORTED: c++03, c++11, c++14`; `REQUIRES: availability-pmr-missing`; `XFAIL: *`.

## Integration Points

The file lives in libc++ implementation-detail tests, so it may exercise private `std::__...` APIs and ABI switches in addition to standard surface behavior. It connects the tested behavior to public headers such as `deque`, `forward_list`, `list`, `map`.

## Risks

Diagnostic wording and availability can vary by compiler, so the expected-error and expected-warning annotations must stay synchronized with Clang verify behavior. ABI-sensitive layout or trait checks are intentionally brittle; implementation refactors must preserve the encoded size, triviality, or representation contract.

## Test/Build Signals

Relevant lit gates are `UNSUPPORTED: c++03, c++11, c++14`; `REQUIRES: availability-pmr-missing`; `XFAIL: *`. Passing signal is a successful verify run with all 33 expected diagnostic marker(s) matched and no unexpected diagnostics.
