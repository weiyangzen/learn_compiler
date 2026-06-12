# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fd_array.c

## Purpose
Tests `BPF_PROG_LOAD` `fd_array` semantics for binding extra map and BTF FDs to a program, including duplicates, referenced objects, trash entries, and oversize arrays.

## Important APIs/data structures
Uses raw `bpf_map_create`, `bpf_btf_load`, `bpf_prog_load`, `bpf_prog_get_info_by_fd`, and `struct bpf_prog_info.map_ids`. Helpers create maps/BTF blobs and verify object IDs remain alive.

## Control flow
Subtests load a trivial XDP program with different `fd_array` inputs. They query bound map IDs, close original FDs to check retained references, include duplicated/referenced maps, include BTF FDs, test garbage entries, and validate too-large arrays fail.

## Dependencies
Requires raw BPF syscall support, BTF loading, and verifier acceptance of the trivial map-lookup program.

## Integration points
Exercises kernel program-load reference acquisition exposed through libbpf load opts.

## Risks
Object lifetime checks depend on global ID lookup permissions.

## Test/build signals
Success is exact `nr_map_ids`, object existence after FD close, and expected load failures for invalid arrays.
