# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_permute.c

## Purpose
Tests `btf__relocate` behavior after base and split BTF type order is permuted, ensuring relocation is based on type identity rather than original IDs alone.

## Important APIs/data structures
Uses `struct btf`, `btf__new_empty`, `btf__new_empty_split`, BTF add APIs, `btf__distill_base`, `btf__relocate`, raw validation helpers, and custom check routines for base and split layouts.

## Control flow
The base subtest creates types, permutes or relocates them, and validates the expected base layout. The split subtest builds a split BTF over a base, references base and split types, relocates against the target base, and checks all remapped references.

## Dependencies
Depends on libbpf BTF construction/relocation and `btf_helpers.h`.

## Integration points
Targets libbpf BTF relocation, especially for workflows where BTFs have equivalent types but nonmatching numeric IDs due to deduplication or reordering.

## Risks
Relocation can mis-map types if identities are ambiguous or if anonymous/duplicate types are not handled consistently. Raw expected output is sensitive to type ordering.

## Test/build signals
Pass signals are successful raw validations and zero return from relocation. Subtests are dispatched through `test_btf_permute()`.
