# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_tcp_ca.c

## Purpose

This file tests BPF TCP congestion-control struct-ops programs. It covers DCTCP and cubic behavior, socket storage interaction, invalid license and unsupported helper failures, fallback congestion control, link update semantics, incomplete/unsupported ops, kfunc loading, and auto-attach behavior.

## Important APIs/data structures

- Skeletons: `bpf_dctcp`, `bpf_cubic`, `bpf_tcp_nogpl`, `tcp_ca_update`, `bpf_dctcp_release`, `tcp_ca_write_sk_pacing`, `tcp_ca_incompl_cong_ops`, `tcp_ca_unsupp_cong_op`, `tcp_ca_kfunc`, and `bpf_cc_cubic`.
- `struct cb_opts` passes congestion-control name and optional socket-storage map fd into network helper callbacks.
- Network helpers: `start_server_str()`, `connect_to_fd_opts()`, and `send_recv_data()`.
- Struct-ops APIs: `bpf_map__attach_struct_ops()`, `bpf_map__set_autoattach()`, `bpf_link__update_map()`, and raw `bpf_link_update()` with `BPF_F_REPLACE`.
- Libbpf logging hook `libbpf_debug_print()` captures expected verifier/load messages.

## Control flow

`test_bpf_tcp_ca()` dispatches many subtests. Common helpers set `TCP_CONGESTION` on sockets before connection setup and transfer 10 MiB to exercise the congestion-control callbacks. `test_cubic()` attaches `bpf_cubic`, runs traffic, and checks callback and nodelay rejection counters. `test_dctcp()` attaches `bpf_dctcp`, stores expected socket state in a map during client socket setup, confirms the state is consumed, transfers data, and checks the BPF-side storage result. `test_dctcp_autoattach_map()` validates skeleton auto-attach for the DCTCP struct-ops map.

Negative tests install a libbpf print hook and expect specific failures for a non-GPL struct-ops program, `bpf_setsockopt` use from release, unsupported congestion op `get_info`, and incomplete congestion ops at attach time. Fallback tests configure DCTCP rodata to fall back to cubic and verify server-side congestion-control state plus `-EBUSY` counts. Update tests attach one congestion-control map, run traffic, update or fail to update the link to another map, and verify which BPF counters advance. Link replacement tests validate `BPF_F_REPLACE` with wrong and correct old map fds. The kfunc and `bpf_cc_cubic` tests check load/attach viability for newer interfaces.

## Dependencies

The file depends on `test_progs.h`, `network_helpers.h`, TCP socket APIs, and all included skeletons. Runtime requires kernel BPF struct-ops TCP congestion-control support, relevant kfunc support, and permissions to attach congestion-control algorithms.

## Integration points

The exported entrypoint is `test_bpf_tcp_ca()`. It integrates BPF struct-ops maps with actual TCP sockets through `TCP_CONGESTION` setsockopt, BPF socket local storage, libbpf skeleton auto-attach, and BPF link update/replace UAPI.

## Risks

The tests depend on real TCP behavior and can be sensitive to kernel congestion-control availability. Error-message substring checks may need updates if verifier or libbpf diagnostics change. Link update tests reuse the same congestion-control name through different maps, so incorrect cleanup or lingering registrations could affect later subtests.

## Test/build signals

Build success requires all TCP CA skeletons. Runtime success requires data transfer through BPF congestion controls, expected BPF counters and storage values, expected load/attach failures for invalid programs, successful and failed link updates as appropriate, and clean destruction of all struct-ops links.
