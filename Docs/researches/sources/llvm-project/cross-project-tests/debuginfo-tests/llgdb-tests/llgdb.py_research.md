# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/llgdb.py

## Purpose
Python support module in this debug-info test subset. Module documentation begins: A gdb-compatible frontend for lldb that implements just enough.

## Important APIs/Data Structures
- function on_exit() at line 65.
- module-level data/constants: lldb_python_path, parser, args, debugger, arch, target.

## Control Flow
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: ArgumentParser, add_argument, parse_args, Create, SkipLLDBInitFiles, register, SetAsync, CreateTargetWithFileAndArch, len, insert.

## Dependencies
- imports subprocess
- imports platform
- imports os
- imports sys
- imports argparse
- imports atexit
- imports re
- imports lldb
- imports lldb

## Integration Points
- Integrates with debugger controller abstractions that produce DextIR program state.

## Risks
- LLDB Python API availability and version differences can change adapter behavior.
- CLI option changes can silently break lit RUN lines and user-facing invocation contracts.
- Process launching and timeout behavior depends on environment, quoting, and cleanup paths.

## Test/Build Signals
- No embedded lit RUN directives; validation is by import and higher-level Dexter tool tests.
