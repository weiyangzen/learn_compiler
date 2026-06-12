# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cg_storage_multi.c

## Purpose
Tests cgroup local storage behavior when multiple programs are attached across parent and child cgroups and across ingress/egress attach types.

## Important APIs/data structures
Uses skeletons `cg_storage_multi_egress_only`, `cg_storage_multi_isolated`, and `cg_storage_multi_shared`; `struct cgroup_value`; `struct bpf_cgroup_storage_key`; `bpf_program__attach_cgroup`; and map lookup helpers.

## Control flow
The serial test creates parent and child cgroups. Subtests attach different combinations of egress and ingress programs to parent and child, generate UDP traffic from the child cgroup, and assert invocation counts plus per-cgroup storage values.

## Dependencies
Depends on cgroup helpers, network helpers, cgroup storage maps, UDP socket helpers, and skeleton BSS counters.

## Integration points
Validates kernel cgroup storage selection for inherited cgroup program execution and for shared versus attach-type-isolated storage maps.

## Risks
Traffic generation must occur after joining the intended cgroup. Storage keys differ between isolated and shared modes, so key construction errors can look like missing storage.

## Test/build signals
Pass signals are exact invocation counts, expected storage counters for parent/child and ingress/egress, and `ENOENT` for storage entries that should not exist.
