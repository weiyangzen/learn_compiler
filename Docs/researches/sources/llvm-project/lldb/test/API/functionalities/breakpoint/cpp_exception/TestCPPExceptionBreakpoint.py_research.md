# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/cpp_exception/TestCPPExceptionBreakpoint.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for cpp exception.
- It exposes test entry points `test_cpp_exception_breakpoint`, `test_dummy_target_cpp_exception_breakpoint`.
- The primary test case class is `TestCPPExceptionBreakpoint` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestCPPExceptionBreakpoint`.
- Test methods: `test_cpp_exception_breakpoint`, `test_dummy_target_cpp_exception_breakpoint`.
- Helper/callback methods: `setUp`, `do_cpp_exception_bkpt`, `do_dummy_target_cpp_exception_bkpt`.
- LLDB/SB API surface includes `lldb.SBError`, `lldb.SBFileSpec`, `lldb.eLanguageTypeC_plus_plus`, `lldbutil.get_threads_stopped_at_breakpoint`, `self.assertEqual`, `self.assertTrue`, `self.build`, `self.dbg`, `self.do_cpp_exception_bkpt`, `self.do_dummy_target_cpp_exception_bkpt`, `self.getBuildArtifact`, `self.get_process_working_directory`, `self.main_source`, `self.main_source_spec`, `self.target`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@add_test_categories(["pyapi"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24538")`, `@add_test_categories(["pyapi"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24538")`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.c`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_cpp_exception_breakpoint`, `test_dummy_target_cpp_exception_breakpoint`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
