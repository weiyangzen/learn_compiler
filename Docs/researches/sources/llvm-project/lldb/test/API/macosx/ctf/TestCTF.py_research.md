# Research: sources/llvm-project/lldb/test/API/macosx/ctf/TestCTF.py

## Purpose
Python LLDB API test driver for Compact C Type Format symbol loading.

## Important APIs/Data Structures
File size: 97 lines. classes: TestCTF Python functions/tests/helpers: no_ctf_convert, no_objcopy, test, test_compressed, do_test.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipTestIfFn(no_ctf_convert), skipTestIfFn(no_objcopy), skipUnlessDarwin, builds or opens the fixture, drives LLDB through SB APIs and commands, including `log enable -v lldb symbol`; `target symbols add {}`; `target variable foo`; `target variable foo.n.i`; `target variable foo.n.s`; `target variable foo.n.c`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldbsuite.test.lldbutil, lldbsuite.test.lldbtest, lldbsuite.test.decorators, shutil, os; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior; ctfconvert and objcopy tooling.

## Integration Points
Same-directory listed companions: Makefile, test.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.
