# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fork_basic_logging.cpp

## Purpose
Checks basic XRay logging distinguishes parent and child process/thread IDs after `fork()`.

## Important APIs/Data Structures
Defines platform `syscall_gettid`, `parent_tid`, instrumented functions with `clang::xray_log_args(1)`, and fork-based parent/child paths.

## Control Flow
The parent records its TID, forks, parent and child each call a dispatcher, and the largest log is converted to YAML to verify distinct process/thread records and arguments.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Forking with runtime state is delicate; selecting the largest log file assumes it is the relevant combined trace.

## Test/Build Signals
RUN requires x86_64 and built-in LLVM tree, converts the log with `llvm-xray`, and checks `TRACE-DAG` parent/child records.
