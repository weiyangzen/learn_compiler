# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/netbsd-core/TestNetBSDCore.py

## Purpose
Verifies LLDB's NetBSD ELF core reader across single-LWP, thread-signaled, and process-signaled crash dumps for amd64 and aarch64.

## Important APIs and Data Structures
Shared helpers validate `SBProcess` state, memory-region enumeration, thread stop reasons, stack backtraces, register-backed stack frames, and loaded executable/core fixture pairs. Imports/dependencies visible in the file are `import signal`, `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfLLVMTargetMissing("AArch64")`, `@skipIfLLVMTargetMissing("X86")`. Test methods covered here are `test_aarch64_single_threaded`, `test_amd64_single_threaded`, `test_aarch64_thread_signaled`, `test_amd64_thread_signaled`, `test_aarch64_process_signaled`, `test_amd64_process_signaled`. Command strings referenced include `Test single-threaded aarch64 core dump.`, `Test single-threaded amd64 core dump.`, `Test double-threaded aarch64 core dump where thread 2 is signalled.`, `Test double-threaded amd64 core dump where thread 2 is signalled.`, `Test double-threaded aarch64 core dump where process is signalled.`, `Test double-threaded amd64 core dump where process is signalled.`.

## Control Flow
The common path constructs a target for a saved executable, loads a matching `.core`, checks memory/process invariants, then delegates per-scenario stack checks to subclasses.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import signal`, `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
The file binds the NetBSD postmortem core plugin to fixture programs and saved cores produced from `1lwp_SIGSEGV.c`, `2lwp_t2_SIGSEGV.c`, and `2lwp_process_SIGSEGV.c`.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
