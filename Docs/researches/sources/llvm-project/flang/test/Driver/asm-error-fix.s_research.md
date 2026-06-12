# Research: sources/llvm-project/flang/test/Driver/asm-error-fix.s

## Purpose
Negative driver fixture verifying that Flang rejects assembly source input rather than silently forwarding or compiling it.

## Important APIs/Data Structures
The file is assembly-like text plus lit RUN/CHECK comments; no reusable API or data structure exists.

## Control Flow
Lit invokes `%flang -c` on the file under `not`; the driver diagnoses unsupported assembly input and FileCheck matches the error.

## Dependencies
Depends on the Flang driver, lit `not`, and FileCheck. It does not depend on an assembler because rejection happens before assembly.

## Integration Points
Integrated with driver input-kind validation tests.

## Risks
Risks are diagnostic wording changes and driver behavior changes that start accepting or forwarding `.s` inputs.

## Test/Build Signals
Test signal is the negative Driver lit test failing unless the expected diagnostic appears with nonzero exit status.
