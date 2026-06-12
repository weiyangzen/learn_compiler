# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_devmap_attach.c

## Purpose
Tests BPF programs attached to DEVMAP entries, verifier attach-type rules, frags compatibility, and live redirect execution on loopback and veth.

## Important APIs/Data Structures
Uses `test_xdp_with_devmap_helpers`, `test_xdp_with_devmap_frags_helpers`, `test_xdp_devmap_helpers`, and `test_xdp_devmap_tailcall` skeletons, `struct bpf_devmap_val`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_xdp_attach`, `bpf_prog_get_info_by_fd`, and expected attach type `BPF_XDP_DEVMAP`.

## Control Flow
Loopback and veth subtests attach redirect programs, update DEVMAP entries with DEVMAP programs, verify stored program IDs, run live-frame packets, and reject invalid direct device attachment or incompatible entry programs. Verifier subtests check that egress-ifindex access and tailcall programs require the correct attach type.

## Dependencies
Depends on netns/veth support, loopback ifindex 1, `test_progs.h`, `network_helpers.h`, and four devmap skeletons.

## Integration Points
Integrates XDP redirect, DEVMAP entry program attachment, verifier attach typing, tailcalls, and netdev live-frame delivery.

## Risks
Frags/non-frags compatibility and attach types are strict. Driver-mode veth attach may depend on kernel support and network setup cleanup.

## Test/Build Signals
Success includes matching devmap program IDs, successful live-frame test-run, expected rejection of non-DEVMAP or mismatched-frags programs, and expected load success/failure for tailcall attach-type combinations.
