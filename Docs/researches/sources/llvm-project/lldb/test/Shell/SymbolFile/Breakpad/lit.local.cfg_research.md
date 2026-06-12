# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/lit.local.cfg

## Purpose
This local lit configuration declares `.yaml` files as tests for the Breakpad symbol-file directory.

## Important APIs/Data Structures
The only configuration object used is `config.suffixes`, assigned to `['.yaml']`.

## Control Flow
At lit discovery time, this file restricts runnable tests in the directory to YAML files. It does not mark features unsupported or set environment variables.

## Dependencies
It depends on LLVM lit and parent LLDB test configuration. Individual YAML tests carry their own `REQUIRES` and `RUN` lines.

## Integration Points
It applies to Breakpad shell tests, including YAML files that are both test scripts and `yaml2obj` inputs.

## Risks
Adding non-YAML Breakpad tests under this directory would require updating the suffix list. Conversely, YAML input-only files under this directory may be discovered if placed at the wrong level.

## Test and Build Signals
The signal is lit discovery: top-level Breakpad `.yaml` tests should be found and run, while other suffixes are ignored.
