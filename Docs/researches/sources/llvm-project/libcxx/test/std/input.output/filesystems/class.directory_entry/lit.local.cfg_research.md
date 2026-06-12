# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/lit.local.cfg

## Purpose
Provides a local lit configuration gate for the `class.directory_entry` filesystem tests.

## Important APIs/Data Structures
Uses lit's `config.available_features` and `config.unsupported` configuration objects; no C++ library APIs are declared or tested in this file.

## Control Flow
At lit configuration time, the file checks whether `no-filesystem` is present in available features. If so, it marks the directory unsupported so contained tests are skipped.

## Dependencies
Depends on LLVM lit configuration state supplied by the libc++ test runner.

## Integration Points
Integrates this directory with the broader libc++ test feature system, preventing filesystem tests from running in configurations without filesystem support.

## Risks
If the feature name drifts, tests may run in unsupported environments or be skipped unnecessarily.

## Test/Build Signals
The build/test signal is lit collection behavior: configurations advertising `no-filesystem` should mark these tests unsupported.
