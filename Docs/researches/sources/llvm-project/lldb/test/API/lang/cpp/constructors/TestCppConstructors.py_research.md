# Research: sources/llvm-project/lldb/test/API/lang/cpp/constructors/TestCppConstructors.py

## Purpose
- LLDB API test module with 2 test method(s): test_constructors, test_constructors_new.
- Defines test class structure: TestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestCase`.
- Test entry points: `test_constructors`, `test_constructors_new`.
- Decorators/constraints: `@skipIfWasm  # no expression evaluation`, `@expectedFailureAll(bugnumber="llvm.org/pr50814", compiler="gcc")`, `@skipIfWindows  # Can't find operator new.`, `@skipIfLinux  # Fails on some Linux systems with SIGABRT.`.
- Referenced LLDB/test objects include `TestCase`, `TestBase`, `lldb.SBFileSpec`, `ClassWithImplicitCtor`, `ClassWithOneCtor`, `ClassWithMultipleCtor`, `ClassWithDeletedCtor`, `ClassWithDeletedDefaultCtor`, `FIXME`, `It`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.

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
