# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/comp_dir_symlink/TestCompDirSymLink.py

## Purpose
- This Python API test module exercises LLDB breakpoint functionality coverage for comp dir symlink.
- It exposes test entry points `test_symlink_paths_set`, `test_symlink_paths_set_procselfcwd`, `test_symlink_paths_unset`, `test_symlink_paths_empty`.
- The primary test case class is `CompDirSymLinkTestCase` and it is run by the LLDB API test harness.

## Important APIs/Data Structures
- Imports: `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.
- Classes: `CompDirSymLinkTestCase`.
- Test methods: `test_symlink_paths_set`, `test_symlink_paths_set_procselfcwd`, `test_symlink_paths_unset`, `test_symlink_paths_empty`.
- Helper/callback methods: `setUp`, `create_src_symlink`, `doBuild`.
- LLDB/SB API surface includes `lldbutil.run_break_set_by_file_and_line`, `self.addTearDownHook`, `self.assertRaises`, `self.build`, `self.create_src_symlink`, `self.doBuild`, `self.getBuildArtifact`, `self.getBuildDir`, `self.getSourceDir`, `self.line`, `self.runCmd`.

## Control Flow
- The test builds the local fixture before creating or acquiring an `SBTarget`.
- Some coverage drives LLDB command-line operations and checks command status/output in addition to SB API state.

## Dependencies
- Depends on the LLDB Python API and local test-runner import path.
- Decorators/control annotations present: `@skipIf(hostoslist=["windows"])`, `@skipIf(hostoslist=no_match(["linux"]))`, `@skipIf(hostoslist=["windows"])`, `@skipIf(hostoslist=["windows"])`.
- Uses `os` path helpers for locating build artifacts, source files, or Python resolver scripts.

## Integration Points
- Located beside the Makefile/source fixtures that the LLDB API test runner builds or loads.
- References local fixture/script paths such as `main.cpp`, `relative.cpp`.
- Command integration points include `self.runCmd(cmd)`, `self.runCmd("file " + exe, CURRENT_EXECUTABLE_SET)`.

## Risks
- Decorator gates are part of expected platform coverage; changing them can hide or expose platform-specific failures.
- Path canonicalization and source-map behavior are under test; normalizing paths can break the fixture intent.

## Test and Build Signals
- Run signal: execute the corresponding LLDB API test so this file is imported or run under the test harness.
- Expected test selectors include `test_symlink_paths_set`, `test_symlink_paths_set_procselfcwd`, `test_symlink_paths_unset`, `test_symlink_paths_empty`.
- Pass/fail signal comes from Python assertions and LLDB command expectations over SB objects and stopped process state.
