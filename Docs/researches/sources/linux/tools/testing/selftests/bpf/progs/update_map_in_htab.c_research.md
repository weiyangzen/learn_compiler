# Research: sources/linux/tools/testing/selftests/bpf/progs/update_map_in_htab.c

## Purpose
This object defines map-in-map layouts used to test updating hash-of-maps entries. It is primarily declarative and supplies map definitions rather than executable BPF programs.

## Important APIs and Data Structures
The important maps are an inner map template plus `outer_htab_map` and `outer_alloc_htab_map` in `.maps`. The outer maps are hash maps whose values are inner map file descriptors or references, exercising both predeclared and allocated inner-map cases.

## Control Flow
There are no program sections. Control flow is in userspace: libbpf creates maps, then the test updates outer hash entries with inner maps.

## Dependencies
The file depends on BPF map definition macros from `bpf_helpers.h` and Linux BPF UAPI map types.

## Integration Points
Userspace selftests load this object to obtain map definitions and perform update operations against the outer hash maps.

## Risks
Because there is no BPF program, regressions show up as map creation or update failures. Inner-map template compatibility is the central concern.

## Test/Build Signals
Successful object build, map creation, and userspace `bpf_map_update_elem` operations on the outer maps are the expected signals.
