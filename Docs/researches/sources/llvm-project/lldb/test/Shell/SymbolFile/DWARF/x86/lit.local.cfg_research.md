# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/lit.local.cfg

## Purpose
This local lit configuration marks the surrounding `DWARF/x86` test directory unsupported unless the test environment advertises the `x86` feature.

## Important APIs/data structures
The file reads `config.available_features` and sets `config.unsupported = True` when `x86` is absent.

## Control flow
Lit evaluates this Python snippet before running tests in the directory. If the condition matches, tests are skipped during discovery.

## Dependencies
It depends on LLVM lit's `config` object and the test suite's feature detection.

## Integration points
It integrates with the LLDB shell test runner and gates architecture-specific DWARF assembly/object tests.

## Risks
An incorrect feature gate can skip valid tests or run x86-specific assembly on unsupported hosts/targets.

## Test/build signals
There is no standalone RUN line. The visible signal is lit marking this directory unsupported when `x86` is missing.
