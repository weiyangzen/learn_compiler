# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_cpumap_attach.c

## Purpose
Tests attaching BPF programs to CPUMAP entries, including positive ID reporting, redirect execution, and rejection of incompatible program or file descriptor types.

## Important APIs/Data Structures
Uses `test_xdp_with_cpumap_helpers` and `test_xdp_with_cpumap_frags_helpers` skeletons, `struct bpf_cpumap_val`, `bpf_xdp_attach`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_prog_get_info_by_fd`, `BPF_F_TEST_XDP_LIVE_FRAMES`, and `kern_sync_rcu`.

## Control Flow
The non-frags subtest creates a namespace, attaches a redirect XDP program to loopback, updates CPUMAP with a CPUMAP program, verifies the stored program ID, runs a live-frame test packet, checks redirect count, then validates rejection of device attach, non-CPUMAP programs, non-BPF FDs, stale FDs, and frags mismatch. The frags subtest performs the mirror compatibility checks for frags programs.

## Dependencies
Depends on loopback ifindex 1, netns setup, `test_progs.h`, `network_helpers.h`, and the two CPUMAP skeletons.

## Integration Points
Integrates XDP redirect programs with CPUMAP map-entry program attachment and verifier/runtime compatibility checks.

## Risks
Feature compatibility between frags and non-frags programs is strict. Namespace cleanup and live-frame flushing through RCU are required to avoid false negatives.

## Test/Build Signals
Success includes matching CPUMAP program IDs, nonzero redirect count after live-frame test-run, successful detach, and expected `-EINVAL` or `-EBADF` for invalid map-entry updates.
