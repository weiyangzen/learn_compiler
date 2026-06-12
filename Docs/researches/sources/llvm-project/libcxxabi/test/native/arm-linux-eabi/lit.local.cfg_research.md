# Research: sources/llvm-project/libcxxabi/test/native/arm-linux-eabi/lit.local.cfg

## Purpose
Limits ARM Linux EABI native assembly tests to matching host/target triples.

## Important APIs/Data Structures
Uses lit `config.root.host_triple`, `config.root.target_triple`, and `config.unsupported`.

## Control Flow
When host and target triples differ, the local test directory is marked unsupported to avoid trying to execute non-native assembly outputs.

## Dependencies
Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Without this guard, cross builds could assemble/link tests that cannot run on the build host.

## Test/Build Signals
lit configuration signal only: tests in this directory are skipped when host and target do not match.
