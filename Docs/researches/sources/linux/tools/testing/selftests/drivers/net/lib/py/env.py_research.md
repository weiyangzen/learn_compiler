# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/env.py

## Purpose
This module defines the driver network selftest environments used by most Python tests. It supports a single local NIC, a NIC with a remote endpoint, and a netkit-backed container topology for forwarding remote traffic into a namespace.

## Important APIs and Data Structures
`NetDrvEnvBase` loads environment variables or `net.config`, tracks `test_dir` and `net_lib_dir`, and brings devices up in context-manager entry. `NetDrvEnv` selects either `NETIF` or netdevsim. `NetDrvEpEnv` adds remote endpoint handling, IP address state, netdevsim pair creation, command requirements, and hardware-stat settle delay. `NetDrvContEnv` extends endpoint mode with netkit interfaces, IPv6 routes, TC clsact, and BPF redirect setup.

## Control Flow
Environment constructors either consume explicit variables such as `NETIF`, `LOCAL_V4/V6`, `REMOTE_V4/V6`, `REMOTE_TYPE`, and `REMOTE_ARGS`, or create local netdevsim/netns pairs for tests that allow simulation. `NetDrvContEnv` requires IPv6 plus `LOCAL_PREFIX_V6`, creates a netkit pair via rtnetlink, moves one peer into a namespace, configures forwarding and routes, attaches `nk_forward.bpf.o`, and writes prefix/ifindex into the program `.bss` map.

## Dependencies
The module depends on iproute2, ethtool, bpftool, netdevsim, netkit, rtnetlink and netdev generic netlink families, filesystem namespace handles, and the generic `net.lib.py` command wrappers. Remote execution is delegated through `Remote(kind, args, src_path)`.

## Integration Points
All Python driver tests in this subset instantiate one of these classes. The classes coordinate cleanup of netdevsim devices, namespaces, remote objects, sysctl state, TC filters, netkit devices, and BPF programs.

## Risks
The environment layer performs privileged system mutations and must be used as a context manager for reliable cleanup. `__del__` cleanup is best-effort and can run during interpreter teardown. `NetDrvContEnv` writes global IPv6 forwarding and accept_ra sysctls and assumes `LOCAL_PREFIX_V6` does not overlap the local address.

## Test and Build Signals
A healthy environment reaches carrier-up state, resolves remote interfaces, and allows tests to run. Misconfiguration raises ordinary exceptions, `KsftSkipEx`, or `KsftXfailEx` depending on whether a missing capability is expected. No separate build artifact is created.
