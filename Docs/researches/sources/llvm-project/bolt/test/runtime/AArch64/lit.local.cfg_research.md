# Research: sources/llvm-project/bolt/test/runtime/AArch64/lit.local.cfg

## Purpose
This local lit file gates AArch64 runtime tests to appropriate target/host environments.

## Important APIs and Data Structures
It uses the lit `config` object and feature availability inherited from the BOLT top-level configuration.

## Control Flow
Lit evaluates the file on entry to `runtime/AArch64`, marking tests unsupported when AArch64 runtime prerequisites are absent.

## Dependencies
It depends on features such as system Linux, runtime library availability, and registered AArch64 target information supplied by parent configs.

## Integration Points
It integrates AArch64 runtime tests into the broader BOLT lit suite without running them on incompatible builders.

## Risks
Incorrect gating can cause target-specific runtime tests to fail on wrong hosts or be skipped on valid builders.

## Test/Build Signals
Signals are lit skip/run decisions for the AArch64 runtime directory.
