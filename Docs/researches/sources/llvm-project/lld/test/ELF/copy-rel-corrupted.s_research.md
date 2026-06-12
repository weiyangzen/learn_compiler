# Research: sources/llvm-project/lld/test/ELF/copy-rel-corrupted.s

## Purpose
Checks the diagnostic path when a copy relocation cannot be created for a malformed or unsuitable DSO symbol.

## Important APIs/Data Structures
References symbol `x` with a 32-bit PC-relative relocation while `Inputs/copy-rel-corrupted.s` supplies the shared-object side.

## Control Flow
After building the input DSO, linking this object against it is expected to fail. FileCheck validates the concise copy-relocation error.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`; companion input is `Inputs/copy-rel-corrupted.s`.

## Integration Points
Exercises lld's copy relocation eligibility checks and corrupted/edge-case shared symbol handling.

## Risks
An unchecked bad symbol can lead to invalid `.bss` allocation or an output with an impossible relocation.

## Test/Build Signals
The link fails with `cannot create a copy relocation for symbol x`.
