# Research: sources/llvm-project/lldb/test/API/functionalities/process_save_core_minidump/TestProcessSaveCoreMinidump.py

## Purpose
Exercises Linux x86_64 minidump core saving through both the LLDB command interpreter and `SBProcess.SaveCore` for stack, modified-memory, full, thread option, and custom region styles.

## Important APIs and Data Structures
The central helper `verify_core_file` reloads a saved minidump with `LoadCore` and checks process IDs, modules, threads, stack pointer regions, stack red-zone readability, and register preservation including `fs_base`/`gs_base`. Imports/dependencies visible in the file are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfTargetDoesNotSupportThreads()`, `@skipUnlessArch("x86_64")`, `@skipUnlessPlatform(["linux"])`. Test methods covered here are `test_save_linux_mini_dump`, `test_save_linux_mini_dump_thread_options`, `test_save_linux_mini_dump_default_options`, `test_save_linux_minidump_one_region`, `test_save_minidump_custom_save_style`, `test_save_minidump_custom_save_style_duplicated_regions`, `test_invalid_custom_regions_not_included`. Command strings referenced include `Test that we can save a Linux mini dump
        with a subset of threads`, `core.thread.subset.dmp`.

## Control Flow
Tests build and launch the threaded crashing fixture, capture live process/module/thread/register baselines, save minidumps with different options, reload each dump as a core target, validate equivalence, and clean up outputs.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
This file is the main integration surface between `process save-core --plugin-name=minidump`, `SBSaveCoreOptions`, `SBProcess.SaveCore`, and the minidump reader used for reload validation.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
