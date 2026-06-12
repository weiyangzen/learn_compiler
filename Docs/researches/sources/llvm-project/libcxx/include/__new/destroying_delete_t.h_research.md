# Research: sources/llvm-project/libcxx/include/__new/destroying_delete_t.h

## Purpose

Defines the C++20 `std::destroying_delete_t` tag and `std::destroying_delete` constant used by destroying delete overloads.

## Important APIs/data structures

Provides empty tag type `destroying_delete_t` and inline constexpr object `destroying_delete` when C++20 or later is enabled.

## Control flow

No runtime behavior exists; overload resolution uses the tag to select destroying delete functions that combine destruction and deallocation responsibility.

## Dependencies

Depends on libc++ configuration and C++20 feature gates.

## Integration points

Included by `<new>` so user classes can declare destroying delete overloads and compiler/library code can name the standard tag.

## Risks

Availability must match the standard mode. The tag constructor remains explicit to prevent accidental implicit arguments in delete overload resolution.

## Test/build signals

Build signals include C++20 destroying-delete declaration tests and absence in older standards.
