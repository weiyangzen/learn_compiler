# Research: sources/llvm-project/lldb/test/API/functionalities/progress_reporting/clang_modules/TestClangModuleBuildProgress.py

## Purpose
Defines the LLDB API test driver `TestCase` for the `clang_modules` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `TestCase`, test/helper methods `test_clang_module_build_progress_report`, and LLDB public API references `SBDebugger`, `eBroadcastBitProgress`. Imports/dependencies visible in the file are `import os`, `import shutil`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`. Decorators and gates include `@skipUnlessDarwin`. Test methods covered here are `test_clang_module_build_progress_report`. Command strings referenced include `settings set target.clang-module-search-paths '{self.getSourceDir()}'`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import shutil`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
