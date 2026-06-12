# Research: sources/llvm-project/libcxx/include/__charconv/chars_format.h

## Purpose

Defines the C++17 floating-point format selector used by `to_chars` and `from_chars` overloads.

## Important APIs and Data Structures

Provides `enum class chars_format { scientific, fixed, hex, general }` plus constexpr bitwise operators `~`, `&`, `|`, `^`, and compound assignments.

## Control Flow

Operators convert the enum to its underlying integer representation, apply the bitwise operation, and cast back. `general` is represented as `fixed | scientific`.

## Dependencies

Depends on `<__utility/to_underlying.h>` and libc++ config.

## Integration Points

Included by floating-point charconv headers and public `<charconv>` to express requested parse/format style.

## Risks

Because the enum is used as a bitmask, operator correctness affects format validation and dispatch. Adding values must preserve mask semantics.

## Test/Build Signals

Tests should verify bitmask combinations, default general formatting, C++17 gating, and interactions with floating `to_chars`/`from_chars` overload selection.
