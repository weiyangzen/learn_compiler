# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_map_ret_val.c

## Purpose
This file checks verifier handling of map helper return values and map file-descriptor immediates. It targets invalid map FDs, unchecked nullable map-value returns, strict-alignment access, and branch paths that dereference null map lookup results.

## Important APIs/Data Structures
The fixture declares `map_hash_8b`, a one-entry hash map with 64-bit keys and values. It uses `bpf_map_lookup_elem`, `bpf_map_delete_elem`, raw `BPF_PSEUDO_MAP_FD` instruction encoding from `filter.h`, and strict-alignment annotations.

## Control Flow
The invalid-FD program emits a raw map-FD load with FD zero and calls `bpf_map_delete_elem`. The unchecked-return test calls lookup and immediately writes through `R0`. Alignment tests first null-check the lookup result, then write at offset 4 or on a path where the null branch still writes through `R0`.

## Dependencies
The tests depend on verifier helper-argument validation, map-value nullable typing, strict-alignment checking, and raw instruction decoding for pseudo map FDs.

## Integration Points
These are socket-section verifier tests that integrate through libbpf map definitions and expected `__msg` annotations. They are intended to fail during verification, not at runtime.

## Risks
Exact diagnostics can vary as helper validation and alignment reporting evolve. The raw instruction sequence is intentionally low level; replacing it with ordinary C map access would not test invalid-FD decoding.

## Test/Build Signals
Expected failures include `fd 0 is not pointing to valid bpf_map`, `R0 invalid mem access 'map_value_or_null'`, `misaligned value access`, and `R0 invalid mem access` or unprivileged `R0 leaks addr` for the null-branch alignment case.
