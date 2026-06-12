# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xsk.c

## Purpose
Sets up veth-backed AF_XDP test environments and runs the shared XSK test matrix in SKB and driver modes.

## Important APIs/Data Structures
Uses `struct ifobject`, `struct test_spec`, `enum test_mode`, global `tests`, `ifobject_create/delete`, `init_iface`, `test_init`, packet stream helpers, hardware ring-size helpers, and `xsk_xdp_progs` skeleton cleanup.

## Control Flow
`setup_veth()` creates a four-queue veth pair, disables IPv6, optionally enables busy-poll sysfs knobs, sets MTU, and brings links up. `test_xsk()` creates TX/RX ifobjects, configures ifindexes, reads ring/cache/fragment sizing, initializes interfaces, generates default packet streams, runs one selected test function in the requested mode, restores streams, resets ring size if needed, and frees objects. `test_ns_xsk_skb()` and `test_ns_xsk_drv()` iterate all tests after veth setup.

## Dependencies
Depends on `network_helpers.h`, `test_xsk.h`, `xsk_xdp_progs.skel.h`, veth, ethtool/procfs/sysfs helpers, and the shared XSK test library.

## Integration Points
Integrates namespace-less veth setup with the broader AF_XDP test framework and generated XDP programs.

## Risks
Most behavior is delegated to `test_xsk.h` helpers and the `tests` table. Ring-size support, procfs values, busy-poll sysfs knobs, and driver-mode support can vary by environment.

## Test/Build Signals
Success includes veth creation, valid ifindexes, successful interface initialization, generated packet streams, each selected test returning zero or `TEST_SKIP`, and cleanup of packet streams, skeletons, ifobjects, and veth links.
