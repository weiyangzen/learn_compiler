# Research: sources/llvm-project/lldb/unittests/Target/ABITest.cpp

## Purpose
This file tests `MCBasedABI::MapRegisterName`, a helper that rewrites register-name prefixes while preserving numeric suffixes.

## Important APIs/Data Structures
The only LLDB API under test is `MCBasedABI::MapRegisterName(std::string &, llvm::StringRef, llvm::StringRef)`. The test uses a small lambda to apply the mapping and return the mutated string.

## Control Flow
The test maps `"foo"` to `"bar"` and checks exact matches, numeric suffix handling, non-prefix cases, and idempotence when the output prefix is already present. Names such as `foo47x` and `fooo47` should not be rewritten.

## Dependencies
Dependencies are `lldb/Target/ABI.h` and gtest. There are no plugin or target-process dependencies.

## Integration Points
The helper is used by ABI implementations that translate register names across naming conventions. This test protects register alias/name normalization used by expression, unwind, or calling-convention code.

## Risks
Overly broad prefix rewriting could corrupt unrelated register names. Overly narrow rewriting could miss common numeric register variants such as `foo0` or `foo47`.

## Test/Build Signals
The signal is exact string equality for mapped and unmapped names. Failures indicate a change in prefix-boundary or numeric-suffix handling.
