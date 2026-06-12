# Research: sources/llvm-project/lldb/unittests/Expression/ExpressionTest.cpp

## Purpose
This file tests general expression-layer utilities: parsing/serializing `FunctionCallLabel` and manipulating boolean language options in `EvaluateExpressionOptions`.

## Important APIs/Data Structures
`LabelTestCase` pairs an encoded label string with an expected `FunctionCallLabel` or expected error messages. The parameterized `ExpressionTestFixture` runs all cases. `EvaluateExpressionOptions` stores named boolean language options and returns LLVM `Expected`/`Error` results.

## Control Flow
The parameterized label test attempts to parse each encoded string. Error cases assert exact diagnostic fragments for malformed labels, bad prefixes, and invalid numeric module/symbol IDs. Success cases assert field values, `toString()` stability, and round-trip parsing. The options test checks missing-option errors, setting and flipping two boolean options, and rejection of empty option names.

## Dependencies
The file depends on `lldb/Expression/Expression.h`, target declarations through `lldb/Target/Target.h`, test utilities for error-message arrays, LLVM error matchers, GoogleTest, and GoogleMock.

## Integration Points
Function-call labels are used to encode LLDB-generated expression function metadata. Boolean language options are part of expression evaluation configuration and can be set by language-specific code.

## Risks
The tests assert exact error strings, so diagnostic copy changes require test updates. Label parsing permits lookup names containing colons after the fixed fields; consumers must preserve that behavior to avoid breaking mangled or synthetic names.

## Test/Build Signals
Passing tests indicate expression function labels reject malformed inputs, preserve all fields through serialization, and expression options handle named boolean storage and error reporting consistently.
