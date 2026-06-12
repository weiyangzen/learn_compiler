# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bounds_mix_sign_unsign.c

## Purpose
This verifier suite checks map access bounds when signed and unsigned comparisons are mixed. It targets cases where one bound looks safe in unsigned space but remains unsafe because the signed minimum can be negative.

## Important APIs and Data Structures
`map_hash_8b` provides the map value for access tests. Programs are named around `signed_and_unsigned_*` variants and carry annotations for success or failure. Expected messages include `unbounded min value` and negative minimum diagnostics.

## Control Flow
Each socket program derives an index through a combination of signed and unsigned comparisons, then uses it as an offset into a small map value. Positive cases sufficiently constrain both signed and unsigned ranges; negative variants leave one side unconstrained.

## Dependencies
The file depends on BPF map lookup, verifier range tracking, and annotation macros from `bpf_misc.h`.

## Integration Points
The verifier runner loads each annotated section and checks that mixed-sign reasoning matches the expected result.

## Risks
Mixed signed/unsigned reasoning is subtle, and verifier precision improvements can change expected outcomes or messages.

## Test/Build Signals
Expected signals are success for the fully constrained variants and verifier failure for variants with unbounded or negative possible offsets.
