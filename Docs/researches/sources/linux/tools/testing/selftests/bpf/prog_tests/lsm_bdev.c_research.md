# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lsm_bdev.c

## Purpose
Tests BPF LSM block-device integrity hooks using a dm-verity device layered over loopback files. It verifies that the BPF program records dm-verity roothash metadata and allocation hook activity.

## Important APIs/data structures
Uses `lsm_bdev.skel.h` and a host mirror of BPF-side `struct verity_info` with `has_roothash`, `sig_valid`, and `setintegrity_cnt`. Shell helpers run `modprobe`, `losetup`, `veritysetup`, and `dmsetup`. The map under test is `verity_devices`, keyed by the dm device `dev_t` truncated to `__u32`.

## Control flow
The test skips unless root, loop support, dm-verity support, and `veritysetup` are available. It removes stale dm state, creates temporary data/hash images, attaches loop devices, formats verity, loads and attaches the BPF LSM program, opens the dm-verity device, stats `/dev/mapper/bpf_test_verity`, and looks up the device entry in the BPF map. Cleanup removes dm, detaches loop devices, destroys the skeleton, closes fds, and unlinks temp files.

## Dependencies
Requires root privileges, loop devices, dm-verity, userspace `veritysetup`, `dmsetup`, and BPF LSM support.

## Integration points
Integrates BPF LSM hooks with block-device, device-mapper, and dm-verity subsystems. It uses real system devices rather than synthetic test-run contexts.

## Risks
External command availability and permissions dominate reliability. Stale loop/dm devices can interfere, though stale dm cleanup is attempted. `setintegrity_cnt` is allowed to be one or two because signature verification is kernel-config dependent.

## Test/build signals
A pass requires map lookup success, `has_roothash == 1`, `sig_valid == 0`, `setintegrity_cnt` between one and two, and `alloc_count > 0`.
