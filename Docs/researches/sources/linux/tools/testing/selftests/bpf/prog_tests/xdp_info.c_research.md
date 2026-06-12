# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_info.c

## Purpose
Verifies XDP program ID query and feature query behavior on the loopback device.

## Important APIs/Data Structures
Uses `bpf_xdp_query_id`, `bpf_xdp_query`, `bpf_prog_test_load`, `bpf_prog_get_info_by_fd`, `bpf_xdp_attach`, `bpf_xdp_detach`, `struct bpf_prog_info`, and `bpf_xdp_query_opts`.

## Control Flow
`serial_test_xdp_info()` first queries loopback with no XDP attached and expects ID zero, loads `xdp_dummy.bpf.o`, records its program ID, attaches in SKB mode, verifies generic queries return that ID while driver-mode query returns zero, then checks loopback driver-mode feature flags are zero.

## Dependencies
Depends on `test_progs.h`, `linux/if_link.h`, loopback ifindex 1, and `xdp_dummy.bpf.o`.

## Integration Points
Integrates XDP attach state with libbpf query helpers and netdev feature reporting.

## Risks
Assumes loopback starts without XDP and supports the queried modes consistently. Cleanup failure can affect later serial tests.

## Test/Build Signals
Success includes zero IDs before attach, matching attached program ID for generic/SKB queries, zero driver-mode ID, and zero feature flags for loopback driver mode.
