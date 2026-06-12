# Research: sources/llvm-project/lldb/test/API/functionalities/process_crash_info/TestProcessCrashInfo.py

## Purpose
Defines the LLDB API test driver `PlatformProcessCrashInfoTestCase` for the `process_crash_info` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `PlatformProcessCrashInfoTestCase`, test/helper methods `setUp`, `tearDown`, `containsLibmallocError`, `test_cli`, `test_api`, `test_on_sane_process`, and LLDB public API references `SBCommandReturnObject`, `SBStream`, `SBFileSpec`. Imports/dependencies visible in the file are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`, `from lldbsuite.test import lldbtest`. Decorators and gates include `@skipIfAsan  # The test process intentionally double-frees.`, `@skipUnlessDarwin`, `@skipIfAsan  # The test process intentionally hits a memory bug.`, `@skipIfDarwinEmbedded`. Test methods covered here are `test_cli`, `test_api`, `test_on_sane_process`. Command strings referenced include `Test that `process status --verbose` fetches the extended crash
        information dictionary from the command-line properly.`, `Test that lldb can fetch a crashed process' extended crash information
        dictionary from the api properly.`, `Test that lldb doesn't fetch the extended crash information
        dictionary from a 'sane' stopped process.`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`, `from lldbsuite.test import lldbtest`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
