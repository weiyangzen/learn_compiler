# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/overrides_resolver/TestOverridesResolver.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for overrides resolver.
- It exposes test entry points `test_overrides_resolver_resolver_python`, `test_overrides_resolver_resolver_cmd`.
- The primary test case class is `TestOverridesResolver` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import os`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Classes: `TestOverridesResolver`.
- Test methods: `test_overrides_resolver_resolver_python`, `test_overrides_resolver_resolver_cmd`.
- Helper/callback methods: `make_target_and_import`, `import_resolver_script`, `add_override`, `do_test`.
- LLDB/SB API surface includes `lldb.SBCommandReturnObject`, `lldb.SBError`, `lldb.SBStructuredData`, `lldbutil.continue_to_breakpoint`, `lldbutil.run_to_breakpoint_do_run`, `lldbutil.run_to_breakpoint_make_target`, `self.add_override`, `self.assertCommandReturn`, `self.assertEqual`, `self.assertError`, `self.assertGreater`, `self.assertTrue`, `self.build`, `self.ci`, `self.dbg`, `self.do_test` plus 5 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.
- Uses JSON/structured data for serialized breakpoint option verification.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `bkpt_resolver.py`, `main.c`.
- Command integration points include `self.runCmd(command)`, `self.ci.HandleCommand(`, `self.expect("breakpoint override list", substrs=[str(override_id), help_text])`, `self.expect(`, `self.expect(`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_overrides_resolver_resolver_python`, `test_overrides_resolver_resolver_cmd`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
