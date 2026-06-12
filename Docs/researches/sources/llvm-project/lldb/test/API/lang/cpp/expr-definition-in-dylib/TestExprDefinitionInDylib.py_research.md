# Research: sources/llvm-project/lldb/test/API/lang/cpp/expr-definition-in-dylib/TestExprDefinitionInDylib.py

## Purpose
- LLDB API test module with 2 test method(s): test_with_structor_linkage_names, test_no_structor_linkage_names.
- Defines test class structure: ExprDefinitionInDylibTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `ExprDefinitionInDylibTestCase`.
- Test entry points: `test_with_structor_linkage_names`, `test_no_structor_linkage_names`.
- Decorators/constraints: `@skipIfTargetDoesNotSupportSharedLibraries()`, `@skipIf(`, `@skipIfWindows`.
- Referenced LLDB/test objects include `ExprDefinitionInDylibTestCase`, `TestBase`, `SHARED_BUILD_TESTCASE`, `False`, `Required`, `Clang`, `Tests`, `LLDB`, `CXXFLAGS_EXTRAS`, `CreateTarget`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Assertions are expressed through `self.expect` calls such as `"expr Base()", error=True`, `"expr Bar()", error=True`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `lib.h`, `lib.cpp`, `main.cpp`, `Makefile`.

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
