# Research: sources/llvm-project/flang-rt/unittests/Runtime/ListInputTest.cpp

## Purpose
This file tests list-directed internal input from scalar and array character descriptors. It verifies repetition counts, null values, multi-record input, character padding, integer parsing, and invalid input diagnostics.

## Important APIs/data structures
`SetCharacter` pads fixed-width internal records. `StaticDescriptor<1>` and `Descriptor::Establish` model internal character arrays. Runtime APIs include `IONAME(BeginInternalArrayListInput)`, `IONAME(InputAscii)`, `IONAME(InputInteger)`, and `IONAME(EndIoStatement)`. Parameterized gtest coverage uses `testing::TestWithParam`.

## Control flow
Tests establish an internal input descriptor, start a list-input cookie, perform sequential input calls, end the I/O statement, and compare destination buffers or integer arrays. Invalid-format tests use `ASSERT_DEATH` around the failing `InputInteger` call.

## Dependencies
The file depends on `CrashHandlerFixture.h`, runtime descriptor and I/O headers, `flang-rt/runtime/io-error.h`, and gtest. It uses CFI descriptor attributes and fixed-length character semantics.

## Integration points
The tests cover the runtime path used by lowered list-directed READ statements on internal files. They also validate that repeated character constants can span multiple internal records and that null values preserve existing destination values.

## Risks
The invalid-format tests are sensitive to exact diagnostic text. Multi-record character handling depends on correct fixed-length padding and descriptor extents. Empty input and repetition-only forms can regress if list-input state advancement changes.

## Test/build signals
Successful execution indicates robust list-directed parsing across empty, simple, repeated, null, and multi-record input. Death-test failures signal changed crash handling or diagnostic behavior.
