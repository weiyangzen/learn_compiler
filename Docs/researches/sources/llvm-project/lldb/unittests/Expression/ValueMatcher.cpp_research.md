# Research: sources/llvm-project/lldb/unittests/Expression/ValueMatcher.cpp

## Purpose
This file implements custom GoogleTest/GMock matchers and printers for `lldb_private::Value`, making expression tests more readable and precise.

## Important APIs/Data Structures
`FormatValueDetails` renders value type, context type, scalar contents, or host-buffer bytes. `PrintTo` integrates with GoogleTest value printing. `ValueMatcher::MatchAndExplain` and `MatchAndExplainImpl` compare `Value::ValueType`, `Value::ContextType`, scalar values, or host-address buffer bytes. Factory helpers create matchers for scalar, load address, file address, and host-address values, plus `llvm::HasValue` wrappers for `Expected<Value>`.

## Control Flow
Matcher evaluation first validates value type, then context type. For `HostAddress`, it checks buffer byte size and exact byte contents with mismatch diagnostics. For scalar-like values, it compares `Value::GetScalar()` against the expected `Scalar`. Description methods reuse the formatter, and helper functions build typed matchers used throughout `DWARFExpressionTest.cpp`.

## Dependencies
The implementation depends on `ValueMatcher.h`, LLVM formatting/interleaving/raw stream utilities, LLDB `Value`, `Scalar`, and `DataBufferHeap` APIs through headers, and GoogleTest matcher APIs.

## Integration Points
The helpers are shared by expression unit tests to assert `DWARFExpression::Evaluate` results. They bridge LLVM `Expected<Value>` test idioms with GMock matchers and LLDB-specific value/context semantics.

## Risks
The matcher assumes `HostAddress` values should compare by buffer bytes and all other supported value kinds by scalar. If `Value` gains additional payload semantics, matcher logic may need extension. `GetScalar` exists because `Scalar` equality is strict about bit width and signedness, so tests must choose expected scalar shapes carefully.

## Test/Build Signals
Passing expression tests that use these helpers indicate the matchers compile and provide meaningful diagnostics for scalar, address, and host-buffer value mismatches.
