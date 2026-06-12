# Research: sources/llvm-project/lldb/test/API/functionalities/process_save_core_minidump/TestProcessSaveCoreMinidump64b.py

## Purpose
Defines the LLDB API test driver `ProcessSaveCoreMinidump64bTestCase` for the `process_save_core_minidump` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `ProcessSaveCoreMinidump64bTestCase`, test/helper methods `verify_minidump`, `test_minidump_save_style_full`, `test_minidump_save_style_mixed_memory`, and LLDB public API references `eStateStopped`, `SBError`, `SBSaveCoreOptions`, `SBFileSpec`, `eSaveCoreFull`, `eSaveCoreDirtyOnly`. Imports/dependencies visible in the file are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfTargetDoesNotSupportThreads()`, `@skipUnlessArch("x86_64")`, `@skipUnlessPlatform(["linux"])`. Test methods covered here are `test_minidump_save_style_full`, `test_minidump_save_style_mixed_memory`. Command strings referenced include `Verify that the minidump is the same byte for byte as the live process.`, `Bytes differ between live process and core`, `Address range {hex(start_addr)} - {hex(end_addr)} failed to read from live process and core for different reasons`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
