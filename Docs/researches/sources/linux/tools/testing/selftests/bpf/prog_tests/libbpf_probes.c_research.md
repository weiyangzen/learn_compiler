# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/libbpf_probes.c

## Purpose
Tests libbpf feature-probe helpers for program types, map types, and helpers by deriving enum values from kernel BTF and checking probe results.

## Important APIs/Data Structures
Uses `bpf/btf.h`, enum lookup helpers for `bpf_prog_type`, `bpf_map_type`, and `bpf_func_id`, plus `libbpf_probe_bpf_prog_type`, `libbpf_probe_bpf_map_type`, and `libbpf_probe_bpf_helper`.

## Control Flow
Program-type and map-type tests parse BTF, map enum names to IDs, and assert supported probe results. Helper tests iterate declared helper expectations and compare libbpf probe answers to expected support.

## Dependencies
Depends on kernel BTF exposure of BPF enum definitions and libbpf probe support. Helper availability is kernel- and program-type-dependent.

## Integration Points
This file validates libbpf's userspace probing layer, which other loaders use to decide whether BPF features are available before attempting full program loads.

## Risks
Probe expectations can become stale as kernels add or gate features differently. Missing BTF prevents enum-ID discovery and turns the test into an environment failure.

## Test/Build Signals
Passing requires successful BTF parsing, positive enum IDs, non-null enum type lookups, probe result one for supported program/map types, and exact helper probe results for the expected support table.
