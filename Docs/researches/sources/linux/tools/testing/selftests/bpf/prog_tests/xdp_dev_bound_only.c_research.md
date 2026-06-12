# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_dev_bound_only.c

## Purpose
Covers a regression where device-bound XDP programs with `BPF_F_XDP_DEV_BOUND_ONLY` must not be treated as offloaded programs on devices that do not support offload.

## Important APIs/Data Structures
Uses a minimal two-instruction XDP program in `load_dummy_prog`, `bpf_prog_load_opts.prog_ifindex`, `bpf_prog_load_opts.prog_flags`, `BPF_F_XDP_DEV_BOUND_ONLY`, and a veth interface in a temporary netns.

## Control Flow
`test_xdp_dev_bound_only_offdev()` creates a netns and veth, loads one dummy program bound to the veth with `BPF_F_XDP_DEV_BOUND_ONLY`, then tries loading another bound program without flags and expects `-EINVAL` because that path is considered offload on unsupported veth.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, `ip netns`, veth support, and BPF XDP program load APIs.

## Integration Points
Integrates low-level `bpf_prog_load` options with netdev offload decision logic.

## Risks
The test relies on veth not supporting offload and on kernel error reporting staying `-EINVAL` for the unsupported offload case.

## Test/Build Signals
Success is a valid veth ifindex, successful load of the dev-bound-only program, and `-EINVAL` for the otherwise device-bound offload load attempt.
