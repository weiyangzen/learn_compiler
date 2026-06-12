# Research: sources/llvm-project/lldb/test/API/lit.cfg.py

## Purpose
Python LLDB API test driver for LLDB API lit/dotest harness integration. Source docstring/comment: -*- Python -*-.

## Important APIs/Data Structures
File size: 382 lines. Python functions/tests/helpers: mkdir_p, find_sanitizer_runtime, find_shlibpath_var, find_python_interpreter, is_configured, delete_module_cache Make variables: lldb_use_simulator, dotest_cmd Make targets/rules: else YAML top-level keys: else.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as No named items were detected beyond the file-level contract., builds or opens the fixture, drives LLDB through SB APIs and commands, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: os, platform, shlex, shutil, subprocess, sys, lit.formats, lldbtest; LLDB Python/SB API or command interpreter; Darwin debugserver remote protocol.

## Integration Points
Same-directory listed companions: lldbtest.py. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
the file is small, so the main risk is silent drift from companion test expectations.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.
