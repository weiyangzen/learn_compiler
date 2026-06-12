# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/TestScriptedResolver.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for scripted bkpt.
- It exposes test entry points `test_scripted_resolver`, `test_search_depths`, `test_command_line`, `test_bad_command_lines`, `test_copy_from_dummy_target`.
- The primary test case class is `TestScriptedResolver` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import os`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from __get_depth__"""`.
- Classes: `TestScriptedResolver`.
- Test methods: `test_scripted_resolver`, `test_search_depths`, `test_command_line`, `test_bad_command_lines`, `test_copy_from_dummy_target`.
- Helper/callback methods: `make_target_and_import`, `make_target`, `import_resolver_script`, `make_extra_args`, `do_test`, `do_test_depths`, `do_test_cli`, `do_test_bad_options`, `do_test_copy_from_dummy_target`, `cleanup`.
- LLDB/SB API surface includes `lldb.SBCommandReturnObject`, `lldb.SBError`, `lldb.SBFileSpec`, `lldb.SBFileSpecList`, `lldb.SBStream`, `lldb.SBStructuredData`, `lldb.eSymbolContextEverything`, `lldbutil.run_break_set_by_file_and_line`, `lldbutil.run_break_set_by_script`, `lldbutil.run_to_breakpoint_do_run`, `lldbutil.run_to_breakpoint_make_target`, `self.addTearDownHook`, `self.assertEqual`, `self.assertFalse`, `self.assertGreater`, `self.assertGreaterEqual` plus 16 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.
- Uses JSON/structured data for serialized breakpoint option verification.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.c`, `resolver.py`.
- Command integration points include `interp.HandleCommand(command, result)`, `self.expect(`, `self.expect(`, `self.expect(`, `self.expect(`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_scripted_resolver`, `test_search_depths`, `test_command_line`, `test_bad_command_lines`, `test_copy_from_dummy_target`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
