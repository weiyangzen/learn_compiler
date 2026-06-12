# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/gdb.py

## Purpose
This module detects whether the host has a GDB suitable for libc++ debugger tests.

## Important APIs and Data Structures
`check_gdb(cfg)` probes GDB. The exported `features` list contains `host-has-gdb-with-python`, which also adds the `%{gdb}` substitution.

## Control Flow
`check_gdb()` finds `gdb` on `PATH`, then runs it in batch mode with a Python command that creates a breakpoint and assigns commands. If GDB is missing, lacks breakpoint command support, or lacks Python scripting, the feature is disabled.

## Dependencies
It imports `Feature` and `AddSubstitution` from the DSL plus `shutil` and `subprocess`. It depends on a working host `gdb` executable.

## Integration Points
Debugger tests can require `host-has-gdb-with-python` and use `%{gdb}` to invoke the detected tool.

## Risks
The probe runs on the build host, not necessarily the target. GDB output wording is used to detect missing Python. Subprocess failures are treated as lack of support, which is appropriate for feature detection but can hide environment problems.

## Test/Build Signals
The lit feature and `%{gdb}` substitution should appear only when GDB batch Python support works. GDB-dependent tests should be unsupported otherwise.
