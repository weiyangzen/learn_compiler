# Research: sources/llvm-project/lldb/test/API/functionalities/compilation-prefix-map/TestCompilationPrefixMap.py

## Purpose
- This Python API test module exercises LLDB source lookup with compiler debug prefix remapping.
- It exposes test entry points `test_compilation_prefix_map`.
- The primary test case class is `TestCompilationPrefixMap` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `import lldbsuite.test.lldbutil as lldbutil`.
- Classes: `TestCompilationPrefixMap`.
- Test methods: `test_compilation_prefix_map`.
- LLDB/SB API surface includes `lldb.SBFileSpec`, `lldbutil.run_to_source_breakpoint`, `self.build`, `self.filecheck_log`, `self.getBuildArtifact`, `self.getSourceDir`, `self.runCmd`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Execution is driven to a known source/name/scripted breakpoint, then the stopped process, thread, frame, or breakpoint locations are inspected.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIfWindows`, `@skipIfHostIncompatibleWithTarget`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.
- Uses JSON/structured data for serialized breakpoint option verification.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.c`.
- Command integration points include `self.runCmd('log enable lldb module -f "%s"' % log)`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Path canonicalization and source-map behavior are under test; normalizing paths can break the fixture intent.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_compilation_prefix_map`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
