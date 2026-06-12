# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/libbpf_get_fd_by_id_opts.c

## Purpose
Validates libbpf `*_get_fd_by_id_opts` wrappers, especially permission behavior for read-only and writable map FDs and invalid option handling for program, link, and BTF lookups.

## Important APIs/Data Structures
Uses `test_libbpf_get_fd_by_id_opts.skel.h`, `bpf_map_get_info_by_fd`, `bpf_map_get_fd_by_id`, `bpf_map_get_fd_by_id_opts`, `bpf_prog_get_fd_by_id_opts`, `bpf_link_get_fd_by_id_opts`, `bpf_btf_get_fd_by_id_opts`, `struct bpf_map_info`, and map lookup/update helpers.

## Control Flow
The test loads and attaches the skeleton, obtains a map ID, tries legacy and opts-based FD lookup paths, verifies read-only behavior by lookup success and update failure, then requests writable access and verifies update success. It also checks expected `-EINVAL` behavior for unsupported option combinations.

## Dependencies
Depends on kernel object ID APIs, libbpf opts wrappers, generated skeleton maps/links/programs, and permission support for map FD acquisition flags.

## Integration Points
Acts as a libbpf syscall-wrapper regression, tying BPF object IDs from a live skeleton to FD acquisition and access-mode checks.

## Risks
Kernel support for specific flags may vary; tests must distinguish unsupported options from permission bugs. Object lifetime matters because IDs must remain valid while FDs are reacquired.

## Test/Build Signals
Passing signals include skeleton attach, map info lookup, expected failures for legacy/no-option access, successful opts FD acquisition, map lookup value checks, update denial for read-only FD, update success for writable FD, and expected `-EINVAL` for invalid program/link/BTF opts.
