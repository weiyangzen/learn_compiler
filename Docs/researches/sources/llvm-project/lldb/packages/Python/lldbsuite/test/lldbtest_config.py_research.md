# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbtest_config.py

## Purpose
This module is a small configuration holder populated by `dotest.py` during LLDB test initialization. It stores mutable process-wide options consumed by `lldbtest.py` and related helpers.

## Important APIs/Data Structures
- `channels`: list of LLDB log channel/category strings such as `"gdb-remote packets"`.
- `log_success`: boolean controlling whether logs/traces are retained for successful tests.
- `out_of_tree_debugserver`: boolean indicating use of an out-of-tree debugserver.
- `lldbExec`: path to the LLDB command-line executable.
- `inferior_env`: environment variables for inferior processes.

## Control Flow
The module has no functions. It defines defaults at import time, and the test driver mutates these globals before tests run. Other modules read them during setup, process launch, logging, or platform utility operations.

## Dependencies
There are no imports. The module is intentionally dependency-free to avoid initialization cycles.

## Integration Points
`lldbtest.py` reads `channels`, `log_success`, `lldbExec`, and `inferior_env` for log setup, command-line construction, and inferior environment setup. `lldbpexpect.py` uses `lldbExec` to spawn LLDB. `lldbplatformutil.py` uses `lldbExec` to infer the LLDB binary architecture. `lldbgdbproxy.py` consults `channels` to decide verbose proxy logging.

## Risks
Because values are mutable globals, consumers require `dotest.py` or equivalent setup to populate them before use. `lldbExec = None` will break process spawning or architecture detection if read too early. The free-form `channels` list is parsed by string splitting, so malformed entries can cause log setup surprises.

## Test/Build Signals
Signals are indirect. Correct initialization is visible through successful LLDB launches, enabled log channels, retained logs according to `log_success`, and expected inferior environment variables. Early or missing initialization appears as `None` executable paths, missing logs, or failed command construction.
