# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_with_realpath_and_source_map/TestBreakpoint.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for breakpoint with realpath and source map.
- It exposes test entry points `test_file_line_breakpoint_realpath_and_source_map`.
- The primary test case class is `BreakpointTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil, lldbplatformutil`.
- Classes: `BreakpointTestCase`.
- Test methods: `test_file_line_breakpoint_realpath_and_source_map`.
- Helper/callback methods: `setUp`, `buildAndCreateTarget`.
- LLDB/SB API surface includes `lldbutil.run_break_set_by_file_and_line`, `self.addTearDownHook`, `self.assertTrue`, `self.build`, `self.buildAndCreateTarget`, `self.dbg`, `self.getBuildArtifact`, `self.line_in_bar`, `self.line_in_foo`, `self.line_in_main`, `self.line_in_qux`, `self.runCmd`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIf(oslist=["windows"])`, `@skipIf(hostoslist=["windows"])`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.c`, `real/bar.h`, `real/foo.h`, `real/qux.h`, `symlink1/foo.h`, `symlink2/bar.h`, `symlink2/qux.h`, `to-be-mapped/qux.h`.
- Command integration points include `self.runCmd("settings set auto-confirm true")`, `self.addTearDownHook(lambda: self.runCmd("settings clear auto-confirm"))`, `self.runCmd(f'settings set target.source-realpath-prefixes "{cwd}"')`, `self.runCmd("settings clear target.source-realpath-prefixes")`, `self.runCmd(f'settings set target.source-realpath-prefixes "{cwd}"')`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Path canonicalization and source-map behavior are under test; normalizing paths can break the fixture intent.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_file_line_breakpoint_realpath_and_source_map`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
