# Research: sources/llvm-project/lldb/test/API/functionalities/return-value/TestReturnValue.py

## Purpose
Checks LLDB's ability to materialize function return values after `StepOut` and `StepOutOfFrame` across scalar, pointer, struct, vector, nested class, and ABI-sensitive return conventions.

## Important APIs and Data Structures
The test uses `SBThread.GetStopReturnValue`, `SBValue`, `SBError`, ABI name queries, and many helper-return functions from `call-func.cpp`; it gates known problem combinations with expected-failure decorators. Imports/dependencies visible in the file are `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@expectedFailureAll(`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24778")`, `@add_test_categories(["pyapi"])`, `@expectedFailureAll(compiler=["gcc"], archs=["x86_64", "i386"])`, `@skipIf(archs=no_match(["x86_64"]))`, `@skipIf(compiler="clang", compiler_version=["<", "7.0"])`. Test methods covered here are `test_with_python`, `test_vector_values`, `test_for_cpp_support`.

## Control Flow
The flow stops in callee functions, records input or expected local values, steps out, fetches the stop return value, and compares scalar fields or structured children against source-level expectations.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
It is an ABI integration test for LLDB's thread plans, unwind/register restoration, expression/value formatting, and debug-info interpretation for returned aggregate values.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
