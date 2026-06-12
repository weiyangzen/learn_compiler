# Research: sources/llvm-project/lldb/test/API/lang/cpp/modules-import/TestCXXModulesImport.py

## Purpose
- LLDB API test module with 2 test method(s): test_expr, test_expr_failing_import.
- Defines test class structure: CXXModulesImportTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `import shutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `CXXModulesImportTestCase`.
- Test entry points: `test_expr`, `test_expr_failing_import`.
- Decorators/constraints: `@skipUnlessDarwin`, `@skipIf(macos_version=["<", "10.12"])`, `@skipIf(compiler="clang", compiler_version=["<", "14.0"])`.
- Referenced LLDB/test objects include `Test`, `C`, `CXXModulesImportTestCase`, `TestBase`, `Foo`, `Bar`, `Inputs`, `lldb.SBFileSpec`, `Objective`, `THIS_MODULE_DOES_NOT_EXIST`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.
- Assertions are expressed through `self.expect` calls such as `"expr -l Objective-C++ -- @import Bar"`, `"expr -- Bar()", substrs=["success"]`, `"expr -l Objective-C++ -- @import Bar", error=True`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `Makefile`, `main.cpp`.
- Uses the public `lldb` Python API surface for debugger, target, value, type, or breakpoint operations.

## Integration Points
- Integrated by LLDB API test discovery through the `TestBase`-style Python test class and method names.
- Coordinates with the sibling Makefile/C++ fixture files to compile the inferior program used by the assertions.
- Decorator metadata controls platform/compiler/debug-info applicability in the test runner.

## Risks
- Skip/expected-failure decorators must remain aligned with compiler and platform behavior or the suite can hide real regressions.
- String-based debugger command expectations are sensitive to formatting, type printing, and expression parser changes.
- Source-line breakpoints depend on marker comments and fixture layout staying stable.

## Test and Build Signals
- Presence of 2 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
- Passing signals are the expected substrings/patterns in LLDB command or API output.
