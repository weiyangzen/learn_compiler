# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_array_access.c

## Purpose
This verifier test covers array map value access through constants, registers, signed and unsigned variables, read-only arrays, and boundary checks. It verifies both valid and invalid access patterns.

## Important APIs and Data Structures
The file declares several array-style maps, including ordinary, read-only, and read-write variants. Programs are annotated with `__description`, `__success` or `__failure`, expected return values, flags such as `BPF_F_ANY_ALIGNMENT`, and verifier messages about invalid map value access or unbounded memory access.

## Control Flow
Each socket or TC program constructs an index or offset, looks up an array map value, and reads or writes at a computed location. Positive cases prove that bounds checks are sufficient; negative cases intentionally omit floor checks, use invalid max checks, or access exactly beyond the value boundary.

## Dependencies
The file depends on map lookup semantics, socket and TC verifier paths, and `bpf_misc.h` annotation support.

## Integration Points
The verifier runner loads each annotated program and validates map access acceptance or rejection against the embedded expectations.

## Risks
Verifier range-analysis improvements can change which paths are accepted. Expected diagnostic text is part of the test contract.

## Test/Build Signals
The expected signal is a mix of verifier successes and failures matching each annotation, including correct return values for valid read-only map cases.
