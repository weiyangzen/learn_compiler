# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump/TestMiniDump.py

## Purpose
Tests LLDB's legacy minidump loading path by opening Windows/Linux minidump fixtures and checking process metadata, thread metadata, module UUID matching, stack frames, and saved-local-variable behavior.

## Important APIs and Data Structures
The tests create targets, call `LoadCore`, inspect `SBProcess`, `SBThread`, `SBFrame`, modules, register values, and local variables, with Windows-only save-core coverage for deeper stacks. Imports/dependencies visible in the file are `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfLLVMTargetMissing("X86")`, `@skipUnlessWindows  # Minidump saving works only on windows`. Test methods covered here are `test_process_info_in_mini_dump`, `test_thread_info_in_mini_dump`, `test_modules_in_mini_dump`, `test_breakpad_uuid_matching`, `test_stack_info_in_mini_dump`, `test_deeper_stack_in_mini_dump`, `test_local_variables_in_mini_dump`. Command strings referenced include `Test that lldb can read the process information from the minidump.`, `Test that lldb can read the thread information from the minidump.`.

## Control Flow
Each test loads a fixture or builds a crashing executable, stops in the core-backed process, and asserts that LLDB reconstructed the same process state that a live debug session would expose.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
The file integrates the postmortem minidump plugin with LLDB's public Python API and with companion fixtures `main.cpp`, `fizzbuzz.cpp`, and stored minidump data.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
