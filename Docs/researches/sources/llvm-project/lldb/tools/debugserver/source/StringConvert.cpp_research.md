# Research: sources/llvm-project/lldb/tools/debugserver/source/StringConvert.cpp

## Purpose

`StringConvert.cpp` provides small C-string conversion helpers for signed integers, unsigned integers, and doubles with explicit failure values and optional success reporting.

## Important APIs and Data Structures

- `StringConvert::ToSInt64`, `ToUInt64`, and `ToDouble` wrap `strtoll`, `strtoull`, and `strtod`.
- Each function accepts a fail value and optional `bool *success_ptr`.

## Control Flow

Each helper rejects null or empty input, invokes the relevant C parser with the supplied base where applicable, requires the parser to consume the entire string, sets success if requested, and otherwise returns the caller-provided fail value.

## Dependencies

Depends on `<cstdlib>`, `<cstdint>`, and the matching header.

## Integration Points

Used by debugserver components that need strict scalar conversion without bringing in LLVM parsing helpers.

## Risks

The functions do not reset or inspect `errno`, so overflow behavior is not distinguished from a consumed value. `ToUInt64` accepts C library unsigned syntax, including implementation-defined handling of leading minus signs via `strtoull`.

## Test and Build Signals

Build signals are simple compilation in debugserver. Runtime signals include rejection of partially parsed option/packet values and correct success flag behavior.
