# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/select_reuseport.c

## Purpose
This serialized networking test validates BPF `sk_select_reuseport` behavior across reuseport sockarray, sockmap, and sockhash inner map types; TCP/UDP; IPv4/IPv6; loopback/in-any binds; error paths; pass-on-error; syncookie handling; and BPF detach behavior.

## Important APIs/data structures
- Global fds/maps: `result_map`, `tmp_index_ovr_map`, `linum_map`, `data_check_map`, `reuseport_array`, `outer_map`, `sk_fds[]`, and `epfd`.
- `create_maps()` builds the selected inner map and an array-of-maps outer map.
- `prepare_bpf_obj()` opens `test_select_reuseport_kern.bpf.o`, reuses `outer_map`, loads it, and captures BPF map/prog fds.
- `struct cmd` and `struct data_check` come from `test_select_reuseport_common.h` and drive/check BPF selection decisions.
- `test_config()` dispatches named scenarios under a fresh netns.

## Control flow
For each inner map type, `test_map_type()` creates maps, loads the BPF object, and calls `test_all()`. Each socket-type/family/bind configuration creates a netns, enables TCP fastopen, disables syncookies, prepares a reuseport socket group, installs map references, runs one scenario, and cleans maps/sockets. Scenario helpers send data with command payloads, wait on epoll, compare BPF result counters, validate captured skb data, and verify selected socket index or drop/pass behavior. TCP syncookie and detach tests add special sysctl and socket-option flows.

## Dependencies
Requires network namespace support, loopback networking, TCP fastopen/syncookie sysctls, reuseport BPF attachment, sockarray/sockmap/sockhash support, epoll, and compiled BPF object/common header contracts.

## Integration points
This is a broad integration test spanning libbpf object loading, map-in-map reuse, socket APIs, sysctls, netns helpers, and BPF-side maps that report counters/data/line numbers.

## Risks
It mutates network namespace state and sysctls, so serialization and cleanup are important. Network stack behavior can differ by kernel config, especially syncookies, fastopen, and `SO_DETACH_REUSEPORT_BPF`. Fixed array size/order assumptions mirror kernel reuseport socket ordering.

## Test/build signals
Pass requires all map types to create/load, each configuration subtest to observe expected drop/pass counters, skb metadata to match expected addresses/ports/protocols, selected socket indices to match commands, syncookie override cleanup, and detach behavior where supported.
