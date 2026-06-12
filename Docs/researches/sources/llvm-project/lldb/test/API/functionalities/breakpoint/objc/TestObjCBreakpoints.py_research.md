# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/objc/TestObjCBreakpoints.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for objc.
- It exposes test entry points `test_break`.
- The primary test case class is `TestObjCBreakpoints` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import shutil`, `import subprocess`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestObjCBreakpoints`.
- Test methods: `test_break`.
- Helper/callback methods: `setUp`, `check_category_breakpoints`, `check_objc_breakpoints`.
- LLDB/SB API surface includes `lldb.SBFileSpecList`, `lldb.eFunctionNameTypeSelector`, `self.assertEqual`, `self.assertGreater`, `self.assertGreaterEqual`, `self.assertIn`, `self.assertTrue`, `self.build`, `self.check_category_breakpoints`, `self.check_objc_breakpoints`, `self.dbg`, `self.getBuildArtifact`, `self.line`, `self.main_source`, `self.setTearDownCleanup`, `self.target`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@add_test_categories(["objc"])`.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.m`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_break`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
