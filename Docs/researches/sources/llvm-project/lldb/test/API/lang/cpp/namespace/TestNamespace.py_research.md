# Research: sources/llvm-project/lldb/test/API/lang/cpp/namespace/TestNamespace.py

## Purpose
- LLDB API test module with 4 test method(s): test_breakpoints_func_auto, test_breakpoints_func_full, test_breakpoints_a_func_full, test_with_run_command.
- Defines test class structure: NamespaceBreakpointTestCase(TestBase), NamespaceTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `NamespaceBreakpointTestCase`, `NamespaceTestCase`.
- Test entry points: `test_breakpoints_func_auto`, `test_breakpoints_func_full`, `test_breakpoints_a_func_full`, `test_with_run_command`.
- Decorators/constraints: `@skipIfWasm  # no expression evaluation`, `@expectedFailureAll(bugnumber="llvm.org/pr28548", compiler="gcc")`, `@expectedFailureAll(oslist=["windows"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24764")`.
- Referenced LLDB/test objects include `Test`, `NamespaceBreakpointTestCase`, `TestBase`, `A`, `B`, `Create`, `CreateTarget`, `VALID_TARGET`, `lldb.SBFileSpecList`, `Append`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.
- Assertions are expressed through `self.expect` calls such as `"frame variable", VARIABLES_DISPLAYED_CORRECTLY, substrs=slist`, `"type lookup -- my_uint_t", substrs=["unsigned int"]`, `"type lookup -- (anonymous namespace`.
- Debugger commands include `command, RUN_SUCCEEDED`, `"file " + self.getBuildArtifact("a.out"), CURRENT_EXECUTABLE_SET`, `"frame variable &i"`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `ns2.cpp`, `main.cpp`, `ns3.cpp`, `TestNamespaceLookup.py`, `ns.cpp`, `ns.h`, `Makefile`.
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
- Presence of 4 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
- Passing signals are the expected substrings/patterns in LLDB command or API output.
