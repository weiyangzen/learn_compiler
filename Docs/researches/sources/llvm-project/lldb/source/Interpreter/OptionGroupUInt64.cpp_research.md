# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupUInt64.cpp

## Purpose
This file implements a reusable unsigned 64-bit integer option group for commands that need one numeric option.

## Important APIs/Data Structures
The constructor fills a single `OptionDefinition` and initializes `m_value` with default/current `uint64_t` values. `SetOptionValue` parses the string into `m_value`; `OptionParsingStarting` clears it.

## Control Flow
The option is always a required-argument option. During parsing, `m_value.SetValueFromString` handles numeric conversion and returns any `Status` error. Reset clears per-parse state before each command invocation.

## Dependencies
The implementation depends on `OptionGroupUInt64.h`, `OptionParser`, LLDB unsigned integer option value support, and `Status`.

## Integration Points
Commands can reuse this group for counts, sizes, identifiers, limits, or addresses when a generic `uint64_t` option is sufficient.

## Risks
The group performs no range narrowing beyond `uint64_t`; commands that require smaller ranges, nonzero values, or domain-specific limits must validate after parsing. Negative-looking input behavior is delegated to the option value parser.

## Test/Build Signals
Tests should cover decimal/hex parsing if supported by the underlying value type, invalid strings, reset behavior, and command-specific post-parse validation.
