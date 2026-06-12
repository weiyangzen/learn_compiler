# Research: sources/llvm-project/lldb/test/API/lang/cpp/dynamic-value/TestDynamicValue.py

## Purpose
- LLDB API test module with 3 test method(s): test_get_dynamic_vals, test_from_forward_decl, test_from_core_file.
- Defines test class structure: DynamicValueTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `DynamicValueTestCase`.
- Test entry points: `test_get_dynamic_vals`, `test_from_forward_decl`, `test_from_core_file`.
- Decorators/constraints: `@add_test_categories(["pyapi"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24663")`, `@no_debug_info_test`, `@expectedFailureAll(archs=["arm$"]) # Minidump saving not implemented`.
- Referenced LLDB/test objects include `Use`, `Python`, `API`, `C`, `DynamicValueTestCase`, `TestBase`, `Call`, `Find`, `Break`, `Test`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `a.h`, `Makefile`, `pass-to-base.cpp`, `TestCppValueCast.py`, `forward-a.cpp`, `anonymous-b.cpp`, `sbvalue-cast.cpp`.
- Uses the public `lldb` Python API surface for debugger, target, value, type, or breakpoint operations.

## Integration Points
- Integrated by LLDB API test discovery through the `TestBase`-style Python test class and method names.
- Coordinates with the sibling Makefile/C++ fixture files to compile the inferior program used by the assertions.
- Decorator metadata controls platform/compiler/debug-info applicability in the test runner.

## Risks
- Skip/expected-failure decorators must remain aligned with compiler and platform behavior or the suite can hide real regressions.
- Source-line breakpoints depend on marker comments and fixture layout staying stable.

## Test and Build Signals
- Presence of 3 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
