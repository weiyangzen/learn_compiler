# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_xsk.c

## Purpose
This file is the userspace harness for AF_XDP selftests. It configures UMEMs, XSK sockets, XDP programs, packet streams, and TX/RX worker threads, then runs many scenarios covering copy, zero-copy, shared UMEM, multi-buffer packets, invalid descriptors, polling, metadata copy, XDP adjust-tail, statistics, hardware ring sizing, and teardown/reconfiguration behavior.

## Important APIs/data structures
The core public APIs implemented here are `xsk_configure_umem()`, `xsk_configure_socket()`, `init_iface()`, `ifobject_create()`, `ifobject_delete()`, `pkt_stream_generate()`, and the many `testapp_*()` scenario entry points declared in `test_xsk.h`. Important structures come from the header: `struct ifobject`, `struct xsk_socket_info`, `struct xsk_umem_info`, `struct pkt`, `struct pkt_stream`, and `struct test_spec`. The file uses libxsk ring APIs such as `xsk_umem__create()`, `xsk_socket__create()`, `xsk_ring_prod__reserve()`, `xsk_ring_prod__submit()`, `xsk_ring_cons__peek()`, `xsk_ring_cons__release()`, `xsk_socket__fd()`, and `xsk_umem__get_data()`.

## Control flow
Test setup starts from `test_init()` and `__test_spec_init()`, which reset interface roles, socket arrays, packet streams, bind flags, XDP program pointers, MTU, and per-test status. `init_iface()` loads the XDP skeleton and queries device capabilities. `testapp_validate_traffic()` attaches the selected XDP programs, adjusts MTU/ring settings if needed, and delegates to `__testapp_validate_traffic()`. That function starts RX and optionally TX worker threads, synchronizes them with a barrier, and cleans sockets/UMEM when the step completes.

TX flow allocates descriptors from the XSK TX ring in `__send_pkts()`, generates Ethernet and payload data, handles fragmented descriptors with `XDP_PKT_CONTD`, kicks the socket, and drains completions through `complete_pkts()`. RX flow in `__receive_pkts()` kicks/polls, peeks RX descriptors, validates address/offset/payload/metadata, refills the fill ring, releases descriptors, and updates packet progress. Scenario functions mutate the shared `test_spec` before invoking validation, for example by changing frame size, MTU, XDP program, packet validity, fill-ring behavior, socket count, or validation callbacks.

## Dependencies
The file depends on `test_xsk.h`, `network_helpers.h`, `xsk_xdp_common.h`, generated `xsk_xdp_progs.skel.h`, libbpf/libxsk, pthreads, polling, mmap, Linux XDP/AF_XDP UAPI, ethtool ring helpers, and network helper functions such as `xsk_attach_xdp_program()`, `xsk_detach_xdp_program()`, `xsk_update_xskmap()`, `xsk_clear_xskmap()`, `xsk_set_mtu()`, and `set_hw_ring_size()`.

## Integration points
The file is driven by the broader BPF selftest runner through the `testapp_*()` functions listed in `test_xsk.h`. It integrates with generated XDP programs through the skeleton maps/progs, especially the XSK map and BSS fields used for metadata and adjust-tail support. It also integrates with netdev capabilities through `bpf_xdp_query()` and with socket statistics through `getsockopt(SOL_XDP, XDP_STATISTICS)`.

## Risks
The harness is sensitive to kernel, driver, NIC, hugepage, and timing behavior. Multi-buffer and zero-copy coverage is skipped or fails depending on queried feature flags. Thread/barrier cleanup paths must avoid deadlocks if setup fails. Invalid-descriptor tests intentionally exercise error paths, so expected packet streams must stay aligned with kernel validation rules. MTU and hardware ring changes can leave interfaces altered if cleanup is interrupted.

## Test/build signals
Successful runs show packet validation completing with `TEST_PASS` and statistic counters matching expected drop/full/invalid descriptor values. Skip signals are expected when hugepages, multi-buffer, zero-copy, hardware ring sizing, or adjust-tail support is unavailable. Build requires the generated `xsk_xdp_progs.skel.h` and libxsk/libbpf support for AF_XDP helpers.
