# Research: sources/llvm-project/lldb/test/API/functionalities/process_save_core/TestProcessSaveCore.py

## Purpose
Defines the LLDB API test driver `ProcessSaveCoreTestCase` for the `process_save_core` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `ProcessSaveCoreTestCase`, test/helper methods `test_cannot_save_core_unless_process_stopped`, `test_save_windows_mini_dump`, `test_save_core_via_process_plugin`, `test_help`, `test_save_core_to_nonwritable_dir`, `make_readonly`, `cleanup`, and LLDB public API references `eStateStopped`, `SBSaveCoreOptions`, `SBFileSpec`. Imports/dependencies visible in the file are `import os`, `import lldb`, `import tempfile`, `import stat`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfRemote`, `@skipUnlessWindows`, `@skipUnlessPlatform(["freebsd", "netbsd"])`. Test methods covered here are `test_cannot_save_core_unless_process_stopped`, `test_save_windows_mini_dump`, `test_save_core_via_process_plugin`, `test_help`, `test_save_core_to_nonwritable_dir`. Command strings referenced include `Test that SaveCore fails if the process isn't stopped.`, `help process save-core`, `failed to save core file for process to`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `import tempfile`, `import stat`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
