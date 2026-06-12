# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_context_test_run.c

## Purpose
Validates XDP `BPF_PROG_TEST_RUN` context handling and metadata propagation across veth, tuntap, TC, dynptr, clone, and helper paths.

## Important APIs/Data Structures
Uses `test_xdp_context_test_run` and `test_xdp_meta` skeletons, `struct xdp_md`, `bpf_test_run_opts`, AF_PACKET raw sends, tuntap helpers, TC hook/attach APIs, `bpf_xdp_attach`, and `bpf_prog_stream_read` for diagnostic output.

## Control Flow
`test_xdp_context_test_run()` checks valid and invalid synthetic `xdp_md` inputs. `test_xdp_context_veth()` builds two namespaces with a veth pair, attaches XDP and TC programs, sends a test packet, and checks BSS success. `test_xdp_context_tuntap()` runs many subtests through TAP devices and optional mirred cloning to validate metadata and dynptr behavior.

## Dependencies
Depends on `test_progs.h`, `network_helpers.h`, tuntap support, TC clsact, netns, `test_xdp_context_test_run.skel.h`, and `test_xdp_meta.skel.h`.

## Integration Points
Integrates XDP test-run context validation with live packet paths through XDP, TC ingress, TAP, dummy devices, mirred actions, dynptr helpers, and BPF stderr streams.

## Risks
Requires privileged network setup and tuntap availability. Error checks rely on exact `EINVAL`/`E2BIG` paths. Some subtests depend on metadata surviving clone and helper mutations.

## Test/Build Signals
Success includes expected context validation errors, correct rewritten `ctx_out` fields, successful veth/TAP packet delivery, BSS `test_pass` true, and no diagnostic stderr from BPF programs.
