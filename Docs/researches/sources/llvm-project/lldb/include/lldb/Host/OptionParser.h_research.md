# Research: sources/llvm-project/lldb/include/lldb/Host/OptionParser.h

## Purpose
Declares LLDB's portable option-parser facade around getopt-like state.

## Important APIs/Data Structures
`Option` struct mirrors long-option fields, and `OptionParser` exposes `Prepare`, `EnableError`, `Parse`, `GetOptionArgument`, `GetOptionIndex`, `GetOptionErrorCause`, and `GetShortOptionString`.

## Control Flow
A caller acquires/prepares parser state under a mutex, configures error reporting, calls `Parse` with argc/argv and option tables, then reads global parser outputs through accessor methods.

## Dependencies
Uses mutex, string, LLVM `StringRef` and `ArrayRef`, and forward declarations for `option` and `OptionDefinition`.

## Integration Points
Supports LLDB command-line tools and command interpreters that need consistent option parsing across platforms.

## Risks
Underlying parser state is global-like, so locking is important. Short/long option conversion must preserve required and optional argument semantics.

## Test/Build Signals
Tests should cover short and long options, missing arguments, optional arguments, error suppression, option index/cause, and concurrent parser preparation.
