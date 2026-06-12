# Research: sources/llvm-project/libcxx/test/std/input.output/input.output.general/lit.local.cfg

## Purpose
This lit configuration fragment marks the input/output general tests as unsupported in C++03 mode. It shapes how the libc++ test runner selects this directory.

## Important APIs/data structures
Important APIs/data structures include the lit `config.unsupported` set.

## Control flow
The file executes when lit loads the directory configuration and appends the unsupported feature marker before test discovery runs.

## Dependencies
the libc++ lit configuration object.

## Integration points
It is consumed directly by lit before compiling tests in this directory, so it affects selection rather than C++ runtime behavior.

## Risks
an incorrect feature marker can silently skip or enable tests in unsupported dialects.

## Test/build signals
compile/config coverage across 3 source lines.
