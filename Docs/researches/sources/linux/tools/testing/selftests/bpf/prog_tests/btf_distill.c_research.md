# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_distill.c

## Purpose
Researches libbpf split-BTF base distillation and relocation. The test fabricates base and split BTF graphs, distills the minimal base needed by a split BTF, and validates successful and failing relocation scenarios.

## Important APIs/data structures
Uses `struct btf`, `btf__new_empty`, `btf__new_empty_split`, `btf__distill_base`, `btf__relocate`, `btf__load_vmlinux_btf`, BTF add APIs, `btf__raw_data`, `btf__new`, `btf__new_split`, and `VALIDATE_RAW_BTF`.

## Control flow
`test_btf_distill()` runs subtests for normal base distillation, duplicate-name handling, missing/ambiguous relocation errors, embedded composite size mismatch, vmlinux-backed distillation, and endianness preservation. Each subtest constructs BTF types, validates raw layout, distills, relocates, and frees all BTF objects.

## Dependencies
Depends on `test_progs.h`, libbpf BTF APIs, and `btf_helpers.h`. The vmlinux subtest requires kernel BTF exposing `int`.

## Integration points
Exercises libbpf internals used by detached split BTF artifacts and later relocation against a full base BTF. It integrates with the selftest subtest dispatcher through `test__start_subtest`.

## Risks
Type IDs are position-sensitive, so unrelated BTF construction changes can invalidate expected raw dumps. Duplicate names and anonymous composites are high-risk cases because relocation can become ambiguous or duplicate anonymous base types into split BTF.

## Test/build signals
Pass signals are `ASSERT_OK_PTR`, `ASSERT_EQ`, `ASSERT_GT`, and raw dump matches. Expected failures include `-EINVAL` from `btf__relocate` for missing or ambiguous base matches.
