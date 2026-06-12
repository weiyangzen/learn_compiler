# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/no_create-3.c

## Purpose
Exercises `no_create` semantics on compute or data constructs. The central question is whether `no_create` truly suppresses allocation while still allowing access to already-present data.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc enter data create(b)`, `#pragma acc parallel loop no_create(b) no_create(c)`, `#pragma acc exit data copyout(b)`.
Key compile-time constants/macros: `N`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The sequence deliberately toggles whether data is already present before entering a `no_create` region, then inspects resulting device pointers or copied values to distinguish present-path behavior from host fallback. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<float.h>`, `<math.h>`, `<stdlib.h>`.

## Integration Points
The key integration point is how `no_create` clauses feed into device-pointer lookup and implicit mapping rules on compute and data regions.

## Risks
The main risk is accidental implicit mapping: if the compiler/runtime creates data despite `no_create`, pointer identity checks can still look superficially plausible on shared-memory targets.

## Test/Build Signals
The pass condition is the usual self-checking run: the program returns successfully only if all invariants hold.
