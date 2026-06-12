# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/options.cpp

## Purpose
This file tests the optional GWP-ASan options parser for valid settings and failure diagnostics.

## Important APIs/Data Structures
It uses `gwp_asan::options::initOptions`, `getOptions`, `Options`, a `MessageRecorder` printf callback, and fixed error substrings.

## Control Flow
The basic test parses a colon-separated string and checks resulting option fields with no warning output. Failure tests run malformed or invalid option strings and verify that recorded messages contain the expected diagnostic.

## Dependencies
It depends on the test harness, `optional/options_parser.h`, `options.h`, and varargs/string formatting functions.

## Integration Points
The parser is optional but commonly used by supporting allocators to initialize `Options` before allocator startup.

## Risks
The message recorder uses a fixed global buffer and `vsprintf`, so diagnostics longer than expected could overflow in tests. Parser diagnostic strings are test-stable contracts here.

## Test/Build Signals
Passing tests indicate parser field assignment, boolean/integer validation, unknown-option handling, and enabled-mode constraints work.
