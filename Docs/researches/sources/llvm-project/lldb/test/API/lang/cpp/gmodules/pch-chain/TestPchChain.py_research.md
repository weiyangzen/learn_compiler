# Research: sources/llvm-project/lldb/test/API/lang/cpp/gmodules/pch-chain/TestPchChain.py

## Purpose
- LLDB API test module with 2 test method(s): test_expr, test_frame_var.
- Defines test class structure: TestPchChain(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `import os`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestPchChain`.
- Test entry points: `test_expr`, `test_frame_var`.
- Decorators/constraints: `@add_test_categories(["gmodules"])`, `@expectedFailureAll("Chained pch debugging currently not fully supported")`.
- Referenced LLDB/test objects include `Tests`, `AST`, `ClangASTImporter`, `TestPchChain`, `TestBase`, `Chained`, `CreateTarget`, `VALID_TARGET`, `RUN_SUCCEEDED`, `MatrixData`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.
- Debugger commands include `"run", RUN_SUCCEEDED`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `base-pch.h`, `main.cpp`, `Makefile`, `pch.h`.

## Integration Points
- Integrated by LLDB API test discovery through the `TestBase`-style Python test class and method names.
- Coordinates with the sibling Makefile/C++ fixture files to compile the inferior program used by the assertions.
- Decorator metadata controls platform/compiler/debug-info applicability in the test runner.

## Risks
- Skip/expected-failure decorators must remain aligned with compiler and platform behavior or the suite can hide real regressions.
- String-based debugger command expectations are sensitive to formatting, type printing, and expression parser changes.

## Test and Build Signals
- Presence of 2 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
