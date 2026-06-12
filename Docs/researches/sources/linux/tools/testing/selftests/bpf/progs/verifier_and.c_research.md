# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_and.c

## Purpose
This verifier file tests how bitwise AND affects scalar bounds and map access safety. It covers negative operands, invalid range checks, and known subregister values combined with unknown full registers.

## Important APIs and Data Structures
`map_hash_48b` is the map used for pointer/map-value access checks. Programs are annotated with descriptions, expected success or failure, return values, and expected verifier messages such as maximum value outside allowed memory range.

## Control Flow
The socket programs use inline assembly to derive indexes through AND operations, then use those indexes for map-value access or return-code paths. The verifier is expected to reject unsafe ranges and accept the known-subregister case.

## Dependencies
The file depends on BPF map lookup semantics, socket program verification, and `bpf_misc.h` annotations.

## Integration Points
The verifier runner loads the annotated sections and compares outcomes. Map definitions are consumed by the generated skeleton during load.

## Risks
Scalar range analysis improvements can change either acceptance or the specific rejection message.

## Test/Build Signals
Expected signals are failure for invalid AND-derived map indexes and success with the annotated return value for the safe subregister case.
