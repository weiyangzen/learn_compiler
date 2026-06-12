# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/scripted_bkpt/was_hit/TestWasHit.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for was hit.
- It exposes test entry points `test_was_hit_resolver`.
- The primary test case class is `TestWasHit` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import os`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Classes: `TestWasHit`.
- Test methods: `test_was_hit_resolver`.
- Helper/callback methods: `make_target_and_import`, `import_resolver_script`, `make_extra_args`, `do_test`.
- LLDB/SB API surface includes `lldb.SBError`, `lldb.SBStream`, `lldb.eDescriptionLevelFull`, `lldb.eStopReasonBreakpoint`, `lldb.eSymbolTypeCode`, `lldbutil.run_break_set_by_script`, `lldbutil.run_to_breakpoint_do_run`, `lldbutil.run_to_breakpoint_make_target`, `self.assertEqual`, `self.assertIn`, `self.assertTrue`, `self.build`, `self.dbg`, `self.do_test`, `self.expect`, `self.getSourceDir` plus 4 more.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `bkpt_resolver.py`.
- Command integration points include `self.runCmd(command)`, `self.expect(`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Process/thread scheduling and stop ordering can be timing-sensitive.
- Scripted breakpoint callbacks depend on exact LLDB Python callback signatures and `SBStructuredData` argument shapes.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_was_hit_resolver`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
