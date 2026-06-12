# Research: sources/llvm-project/bolt/test/runtime/lit.local.cfg

## Purpose
This lit local configuration disables runtime tests when the environment is not native Linux.

## Important APIs/data structures
It uses `config.available_features` and checks for both `native` and `system-linux`.

## Control flow
At lit discovery time, the conditional sets `config.unsupported = True` unless both required features are present.

## Dependencies
It depends on LLVM lit's feature tracking and the parent test configuration that populates `available_features`.

## Integration points
The file gates the entire BOLT runtime test directory, avoiding cross-compilation failures for tests that execute compiled binaries.

## Risks
A feature misconfiguration can hide real failures or run runtime tests where execution is impossible.

## Test/build signals
The expected signal is lit reporting these tests unsupported in non-native or non-Linux setups.
