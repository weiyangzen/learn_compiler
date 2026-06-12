# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_redir.c

## Purpose
This file validates sockmap and sockhash redirection for SK_MSG and SK_SKB verdict programs across ingress and egress paths. It builds a matrix of socket families/types and checks whether data is redirected, dropped, or left on the peer according to supported kernel combinations.

## Important APIs/data structures
Important structures are `struct maps`, `struct redir_spec`, `struct socket_spec`, and `enum prog_type`. The test uses `create_socket_pairs`, `socket_kind_to_str`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_prog_attach`, `send`, `recv_timeout`, and generated `test_sockmap_redir` skeleton programs/maps. Status bits `SUPPORTED` and `UNSUPPORTED_RACY_VERD` encode expected behavior.

## Control flow
`serial_test_sockmap_redir()` runs both `BPF_MAP_TYPE_SOCKMAP` and `BPF_MAP_TYPE_SOCKHASH`. `test_map()` loads the skeleton for each redirection mode, selects map FDs, attaches the proper SK_MSG or SK_SKB verdict program, and calls `test_redir()`. `test_redir()` creates socket pairs for TCP, UDP, Unix, and vsock variants, then executes intra-protocol and cross-protocol checks. `test_send_redir_recv()` installs input/output sockets, sends a byte, validates receipt and verdict map counters for supported combinations, or calls `handle_unsupported()` for expected unsupported paths.

## Dependencies
The file depends on libbpf, Linux socket APIs, `sockmap_helpers.h`, vm_sockets support for vsock cases, and the `test_sockmap_redir` BPF skeleton.

## Integration points
It integrates with the BPF selftest runner as a serial test and with helper wrappers such as `xbpf_map_update_elem` and `recv_timeout`. The BPF program reads BSS fields `redirect_type` and `redirect_flags` to select map type and ingress/egress behavior.

## Risks
Unsupported combinations are intentionally tested, so support classification must stay aligned with kernel behavior. VSOCK SK_SKB ingress has a known verdict timing race handled by a retry loop. OOB handling and cross-protocol socket queues can be sensitive to kernel networking changes.

## Test/build signals
Build requires skeleton generation for `test_sockmap_redir`. Passing runtime signals include correct subtest names for every matrix row, expected verdict `drop/pass` counts, received payload matching the sent byte for supported cases, and empty queues for unsupported cases.
