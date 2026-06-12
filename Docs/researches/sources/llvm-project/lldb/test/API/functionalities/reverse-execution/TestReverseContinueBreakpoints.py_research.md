# Research: sources/llvm-project/lldb/test/API/functionalities/reverse-execution/TestReverseContinueBreakpoints.py

## Purpose
Defines the LLDB API test driver `TestReverseContinueBreakpoints` for the `reverse-execution` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `TestReverseContinueBreakpoints`, test/helper methods `test_reverse_continue`, `test_reverse_continue_async`, `reverse_continue_internal`, `test_reverse_continue_breakpoint`, `test_reverse_continue_breakpoint_async`, `reverse_continue_breakpoint_internal`, `test_reverse_continue_skip_breakpoint`, `test_reverse_continue_skip_breakpoint_async`, `reverse_continue_skip_breakpoint_internal`, `test_continue_preserves_direction`, `test_continue_preserves_direction_asyhc`, `continue_preserves_direction_internal`, and LLDB public API references `eRunReverse`, `eStateRunning`, `eStateStopped`, `eRunForward`, `eStateExited`. Imports/dependencies visible in the file are `import lldb`, `import time`, `import unittest`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.gdbclientutils import *`, `from lldbsuite.test.lldbreverse import ReverseTestBase`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfRemote`, `@skipIf(`. Test methods covered here are `test_reverse_continue`, `test_reverse_continue_async`, `test_reverse_continue_breakpoint`, `test_reverse_continue_breakpoint_async`, `test_reverse_continue_skip_breakpoint`, `test_reverse_continue_skip_breakpoint_async`, `test_continue_preserves_direction`, `test_continue_preserves_direction_asyhc`. Command strings referenced include `trigger_breakpoint`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import lldb`, `import time`, `import unittest`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.gdbclientutils import *`, `from lldbsuite.test.lldbreverse import ReverseTestBase`, `from lldbsuite.test import lldbutil`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
