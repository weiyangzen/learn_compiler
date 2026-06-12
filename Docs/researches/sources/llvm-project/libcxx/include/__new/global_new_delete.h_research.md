# Research: sources/llvm-project/libcxx/include/__new/global_new_delete.h

## Purpose

Declares replaceable global allocation and deallocation functions, including array, nothrow, sized, and aligned overloads.

## Important APIs/data structures

Declares `operator new`, `operator new[]`, `operator delete`, and `operator delete[]` overload families for plain allocation, `nothrow_t`, sized deallocation, and C++17 `align_val_t` forms. Visibility macros mark them overridable where required.

## Control flow

This header contains declarations only. Runtime allocation behavior is supplied by the library/runtime or by user replacement definitions selected by normal global operator new/delete rules.

## Dependencies

Depends on `size_t`, `align_val_t`, `nothrow_t`, `bad_alloc`, and libc++ compiler/ABI macros for exception specifications and visibility.

## Integration points

Included by `<new>` and used by compiler-generated allocation/deallocation calls and explicit user calls to global operators.

## Risks

Declarations must exactly match language and ABI expectations. Missing or incorrectly conditioned overloads can cause wrong deallocation selection, link failures, or incompatible user replacement behavior.

## Test/build signals

Build signals include language-mode tests for sized and aligned allocation declarations, user replacement tests, and ABI symbol checks. Runtime signals include nothrow returning null on failure and aligned allocation/deallocation pairing.
