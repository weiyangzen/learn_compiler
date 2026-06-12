# Research: sources/llvm-project/lldb/test/API/macosx/find-dsym/bundle-with-dot-in-filename/TestBundleWithDotInFilename.py

## Purpose
Python LLDB API test driver for dSYM discovery for bundles/frameworks. Source docstring/comment: Test that a dSYM can be found when a binary is in a bundle hnd has dots in the filename..

## Important APIs/Data Structures
File size: 86 lines. classes: BundleWithDotInFilenameTestCase Python functions/tests/helpers: setUp, tearDown, test_attach_and_check_dsyms Make variables: exe_name.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipIfRemote, skipUnlessDarwin, skipIf(debug_info=no_match(["dsym"])), builds or opens the fixture, drives LLDB through SB APIs and commands, including `settings set target.exec-search-paths `; `process attach -p `, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: os.path, time, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior; Darwin dSYM generation/loading.

## Integration Points
Same-directory listed companions: Makefile, bundle.c, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.
