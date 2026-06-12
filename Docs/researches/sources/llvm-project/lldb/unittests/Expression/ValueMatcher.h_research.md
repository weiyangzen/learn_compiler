# Research: sources/llvm-project/lldb/unittests/Expression/ValueMatcher.h

## Purpose
This header declares custom matchers and helper functions for asserting LLDB `Value` objects in expression unit tests.

## Important APIs/Data Structures
`ValueMatcher` stores an expected `Value::ValueType`, `Value::ContextType`, expected `Scalar`, and expected host bytes. It declares the `is_gtest_matcher` typedef required by GoogleTest, matcher methods, and a private `MatchAndExplainImpl`. The header also declares `PrintTo`, `MatchScalarValue`, `MatchHostValue`, `IsScalar`, `IsLoadAddress`, `IsFileAddress`, `IsHostValue`, `GetScalar`, and `Expect*` wrappers for `llvm::Expected<Value>`.

## Control Flow
Constructors constrain scalar-style matchers to `Scalar`, `FileAddress`, or `LoadAddress`, and host-byte matchers to `HostAddress`. Test code uses high-level helpers such as `ExpectScalar` or `ExpectHostAddress`, which create GMock matchers suitable for `EXPECT_THAT_EXPECTED`.

## Dependencies
The header depends on `lldb/Core/Value.h`, `lldb/Utility/Scalar.h`, LLVM raw streams and testing support, GoogleTest, and standard integer/vector headers.

## Integration Points
This header is included by `DWARFExpressionTest.cpp` and implemented by `ValueMatcher.cpp`. It is part of the local unit-test support layer for expression evaluation, not a production LLDB API.

## Risks
Assertions in constructors enforce expected value-type categories only in assert-enabled builds. Default context type is often `Invalid`, so tests must explicitly provide `Value::ContextType::RegisterInfo` or similar when context matters.

## Test/Build Signals
Successful compilation confirms the matcher declarations align with LLVM testing support templates and LLDB `Value` APIs. Runtime signal comes from expression tests using these helpers to diagnose value mismatches.
