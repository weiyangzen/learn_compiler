# Research: sources/llvm-project/clang-tools-extra/test/Unit/lit.cfg.py

## Purpose
Defines lit behavior for extra-tools unit tests backed by GoogleTest binaries.

## Important APIs/Data Structures
Sets `config.name`, `config.test_source_root`, `config.test_exec_root`, `config.test_format`, dynamic loader environment variables, and `CLANG_NO_DEFAULT_CONFIG`.

## Control Flow
Selects the loader path variable by platform, prepends Clang/LLVM library directories, configures GoogleTest discovery for binaries ending in `Tests`, and disables default Clang config files.

## Dependencies
Depends on Python `platform`, lit GoogleTest format support, and lit-provided `config`, `os`, and `sys` variables.

## Integration Points
Used by the Unit CMake suite so built test binaries can locate shared libraries and run hermetically.

## Risks
Dynamic library path handling is platform-specific; stale library paths can make tests fail before test code runs.

## Test/Build Signals
Successful lit discovery of `*Tests` executables and clean execution with `CLANG_NO_DEFAULT_CONFIG=1` are the key signals.
