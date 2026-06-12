# Research: sources/llvm-project/compiler-rt/unittests/lit.common.unit.cfg.py

## Purpose
Common lit configuration for compiler-rt GoogleTest unit tests.

## Important APIs/Data Structures
Defines `get_lit_conf`, reads `emulator`, sets `lit.formats.GoogleTest`, clears suffixes, updates PATH, propagates temp variables, and limits Darwin shadow-memory parallelism.

## Control Flow
The config resolves lit params, validates `llvm_tools_dir`, prepends tools to PATH, copies `TMP`/`TEMP`, and optionally sets parallelism groups.

## Dependencies
Depends on lit, `lit.formats`, config attributes, LLVM tools directory, and host environment variables.

## Integration Points
Integrates compiler-rt unit test executables with lit discovery and execution.

## Risks
An invalid tools directory is fatal; parallelism choices affect resource-sensitive tests.

## Test/Build Signals
Lit should discover GoogleTest cases using the selected build mode and optional emulator.
