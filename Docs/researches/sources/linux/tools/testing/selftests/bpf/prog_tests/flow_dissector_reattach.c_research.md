# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/flow_dissector_reattach.c

## Purpose
Exhaustively tests attach, detach, query, and update semantics for flow dissector programs attached by legacy `bpf_prog_attach()` and modern BPF links.

## Important APIs/Data Structures
Uses `bpf_prog_query()`, `bpf_prog_attach()`, `bpf_prog_detach2()`, `bpf_link_create()`, `bpf_link_update()`, `bpf_link_get_info_by_fd()`, `bpf_prog_get_info_by_fd()`, netns FDs, and tiny `BPF_OK` programs loaded with `bpf_test_load_program()`.

## Control Flow
The serial test preserves the initial netns, creates a new netns, loads flow dissector and incompatible programs, then runs scenario helpers for attach/attach, link/link, mixed attach/link conflicts, detach/query behavior, link updates with old-prog checks, invalid options, invalid program types, netns lifetime, and link info.

## Dependencies
Requires network namespace creation, libbpf low-level APIs, flow dissector attach support, and file descriptors for `/proc/self/ns/net`.

## Integration Points
Exercises UAPI compatibility between legacy program attachment and `BPF_LINK_TYPE_NETNS` flow dissector links, including ownership, replacement, and introspection.

## Risks
Netns cleanup and returning to the original namespace are critical. Error expectations rely on exact kernel errno behavior such as `EEXIST`, `E2BIG`, `EINVAL`, and `EPERM`/invalid-program failures.

## Test/Build Signals
Passing signals include correct attached program IDs after each operation, expected failure errno for conflicting operations, link closure detaching programs, and correct `bpf_link_info` netns metadata.
