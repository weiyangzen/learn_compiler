# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_tunnel.c

## Purpose
This end-to-end tunnel suite validates BPF tunnel metadata helpers across VXLAN, IPIP, FOU/GUE, XFRM, GRE/GRETAP, IPv6 GRE, ERSPAN, Geneve, and IP6TNL configurations.

## Important APIs/data structures
The file defines many tunnel device/address constants and small enums for IPIP encapsulation, GRE variants, ERSPAN versions, and IP6TNL cases. It uses `test_tunnel_kern` skeleton programs such as `*_set_tunnel`, `*_get_tunnel`, `xfrm_get_state`, and `xfrm_get_state_xdp`. Helpers create devices with `ip`, attach TC or XDP programs, update `local_ip_map`, and drive `ping`.

## Control flow
`test_tunnel()` launches `test_tunnel_run_tests()` in a separate pthread to isolate namespace changes. The `RUN_TEST` macro creates the base veth/netns topology, runs one tunnel-specific test, and cleans up. Each test configures kernel tunnel endpoints, loads the skeleton, attaches BPF get/set metadata programs to TC and sometimes XDP, performs ping checks over underlay/overlay paths, then deletes tunnel devices.

## Dependencies
Dependencies include `ip`, netns/veth, tunnel kernel modules, XFRM state/policy support, TC attach helpers, XDP attach, ping, and `test_tunnel_kern.skel.h`.

## Integration points
The file is a broad integration point for BPF tunnel metadata helpers, kernel tunnel device drivers, route/neigh configuration, XFRM metadata extraction, and selftest namespace isolation.

## Risks
Network device cleanup is broad but not exhaustive for every helper failure. Many subtests require privileged kernel features and external tools. Thread isolation protects global namespace state but failures can still leave devices/netns behind.

## Test/build signals
Pass is represented by successful setup, BPF attach, ping commands, expected XFRM BSS values, and cleanup for all `RUN_TEST` cases.
