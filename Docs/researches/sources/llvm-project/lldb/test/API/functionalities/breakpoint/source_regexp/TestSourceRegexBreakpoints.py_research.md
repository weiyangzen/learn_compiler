# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/source_regexp/TestSourceRegexBreakpoints.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for source regexp.
- It exposes test entry points `test_location`, `test_restrictions`.
- The primary test case class is `TestSourceRegexBreakpoints` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `TestSourceRegexBreakpoints`.
- Test methods: `test_location`, `test_restrictions`.
- Helper/callback methods: `source_regex_locations`, `source_regex_restrictions`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldb.SBFileSpecList`, `lldb.SBStringList`, `self.assertEqual`, `self.assertTrue`, `self.build`, `self.dbg`, `self.getBuildArtifact`, `self.source_regex_locations`, `self.source_regex_restrictions`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Breakpoints are created through `SBTarget` APIs and validated for locations, names, hit counts, commands, conditions, hardware behavior, or serialization metadata.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `a.c`, `main.c`.

## Risks
- Assertions can become brittle if LLDB command text, stop reasons, or debug-info line tables change.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_location`, `test_restrictions`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
