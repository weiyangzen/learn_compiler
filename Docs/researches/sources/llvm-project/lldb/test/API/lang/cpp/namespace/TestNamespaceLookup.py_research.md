# Research: sources/llvm-project/lldb/test/API/lang/cpp/namespace/TestNamespaceLookup.py

## Purpose
- LLDB API test module with 7 test method(s): test_scope_lookup_with_run_command_globals, test_scope_lookup_with_run_command, test_function_scope_lookup_with_run_command, test_scope_after_using_directive_lookup_with_run_command, test_scope_after_using_declaration_lookup_with_run_command, test_scope_ambiguity_after_using_lookup_with_run_command.
- Defines test class structure: NamespaceLookupTestCase(TestBase).
- Builds the companion C++ fixture before launching LLDB assertions.

## Important APIs and Data Structures
- Imports: `import unittest`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`, `from lldbsuite.test import lldbplatformutil`.
- Classes: `NamespaceLookupTestCase`.
- Test entry points: `test_scope_lookup_with_run_command_globals`, `test_scope_lookup_with_run_command`, `test_function_scope_lookup_with_run_command`, `test_scope_after_using_directive_lookup_with_run_command`, `test_scope_after_using_declaration_lookup_with_run_command`, `test_scope_ambiguity_after_using_lookup_with_run_command`, `test_scope_lookup_shadowed_by_using_with_run_command`.
- Decorators/constraints: `@skipIfWindows  # This is flakey on Windows: llvm.org/pr38373`, `@unittest.expectedFailure  # CU-local objects incorrectly scoped`, `@unittest.expectedFailure  # lldb scope lookup of functions bugs`, `@skipIf(compiler="gcc", oslist=["linux"], debug_info=["dwo"])  # Skip to avoid crash`, `@unittest.expectedFailure  # lldb scope lookup after using declaration bugs`, `@unittest.expectedFailure  # lldb scope lookup ambiguity after using bugs`.
- Referenced LLDB/test objects include `Test`, `NamespaceLookupTestCase`, `TestBase`, `SHARED_BUILD_TESTCASE`, `False`, `Call`, `Break`, `BP_global_scope`, `BP_file_scope`, `BP_ns_scope`.

## Control Flow
- Build phase is invoked from the test before debugger setup.
- The test establishes source breakpoints or breakpoint names/regexes before process launch or expression evaluation.
- Execution advances to a stopped frame, then validates variables, expressions, frames, or symbols at that stop.
- Assertions are expressed through `self.expect` calls such as `"expr -- func()", startstr="error"`.
- Debugger commands include `command, RUN_SUCCEEDED`, `"file " + self.getBuildArtifact("a.out"), CURRENT_EXECUTABLE_SET`.

## Dependencies
- Depends on the imported LLDB test harness modules shown above; no other source files were inspected for this report.
- Companion listed files in the same fixture directory include `ns2.cpp`, `main.cpp`, `ns3.cpp`, `TestNamespace.py`, `ns.cpp`, `ns.h`, `Makefile`.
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
- Presence of 7 `test_*` method(s) is the primary discovery signal.
- Successful `self.build()` and creation of the default executable are required before debugger assertions run.
- Passing signals are the expected substrings/patterns in LLDB command or API output.
