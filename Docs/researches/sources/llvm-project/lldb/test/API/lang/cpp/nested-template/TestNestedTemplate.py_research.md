# Research: sources/llvm-project/lldb/test/API/lang/cpp/nested-template/TestNestedTemplate.py

## Purpose
- LLDB API test module with 2 test method(s): test_simple_template_names, test_no_simple_template_names.
- Defines test class structure: NestedTemplateTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Classes: `NestedTemplateTestCase`.
- Test entry points: `test_simple_template_names`, `test_no_simple_template_names`.
- Decorators/constraints: `@skipIf(compiler=no_match("clang"))`, `@skipIf(compiler_version=["<", "15.0"])`.
- Referenced LLDB/test objects include `Test`, `NestedTemplateTestCase`, `TestBase`, `SHARED_BUILD_TESTCASE`, `False`, `CreateTarget`, `A`, `Inner`, `DATA_TYPES_DISPLAYED_CORRECTLY`, `NS`.

## Control Flow
- Build phase is invoked from the test before debugger setup.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `main.cpp`, `Makefile`.

## Integration Points
- Integrated by LLDB API test discovery through the `TestBase`-style Python test class and method names.
- Coordinates with the sibling Makefile/C++ fixture files to compile the inferior program used by the assertions.
- Decorator metadata controls platform/compiler/debug-info applicability in the test runner.

## Risks
- Skip/expected-failure decorators must remain aligned with compiler and platform behavior or the suite can hide real regressions.

## Test and Build Signals
- Presence of 2 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
