# Research: sources/llvm-project/lldb/tools/debugserver/source/StringConvert.h

## Purpose

`StringConvert.h` declares strict string-to-number helpers in the `StringConvert` namespace for debugserver code.

## Important APIs and Data Structures

- `ToSInt64`, `ToUInt64`, and `ToDouble` expose default fail values and optional `success_ptr`.
- Integer helpers default to base 0 to accept C-style prefixes.

## Control Flow

Callers pass a C string and receive either the parsed full-string value with success set true or the supplied fallback with success set false.

## Dependencies

Depends only on `<cstdint>`.

## Integration Points

Forms a small conversion boundary for debugserver code that avoids heavier LLDB/LLVM APIs.

## Risks

The API reports only boolean success, not detailed parse or range errors. Null and empty strings are treated identically as failures.

## Test and Build Signals

Header build success and callers checking `success_ptr` are the key signals. Behavior is indirectly exercised wherever debugserver parses numeric packet or option fields.
