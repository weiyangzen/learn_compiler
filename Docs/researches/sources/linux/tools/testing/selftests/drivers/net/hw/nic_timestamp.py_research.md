# Research: sources/linux/tools/testing/selftests/drivers/net/hw/nic_timestamp.py

## Purpose
This Python kselftest validates hardware timestamp configuration on a NIC through both the ethtool netlink API and the legacy `SIOCGHWTSTAMP` / `SIOCSHWTSTAMP` ioctls. It verifies that every advertised TX timestamp type and RX timestamp filter can be applied and read back consistently across the two control planes.

## Important APIs and Data Structures
The file mirrors kernel ABI structures with `ctypes`: `hwtstamp_config` holds `flags`, `tx_type`, and `rx_filter`, while `ifreq` carries the interface name and pointer to that config. Netlink access goes through `EthtoolFamily.tsinfo_get()`, `tsconfig_get()`, and `tsconfig_set()`. Assertions use `ksft_eq()` and `ksft_ge()`, and unsupported timestamping paths raise `KsftSkipEx`.

## Control Flow
`main()` opens `NetDrvEnv` on a real device, attaches an `EthtoolFamily`, and runs four cases: TX ioctl, TX netlink, RX ioctl, and RX netlink. The shared helpers first capture the original timestamp configuration, enumerate supported modes via `tsinfo_get()`, apply each advertised mode, read back through both APIs, and finally restore the original netlink config.

## Dependencies
The test depends on Python `ctypes`, `fcntl`, sockets, the local driver-test `lib.py` harness, an operational netdevice, ethtool netlink timestamp support, and the kernel hwtstamp ioctl ABI. It explicitly disables netdevsim-only behavior by passing `nsim_test=False`.

## Integration Points
It is part of the hardware NIC selftest suite and exercises driver implementations of `ndo_hwtstamp_get`, `ndo_hwtstamp_set`, and ethtool timestamp netlink operations. It also checks ABI parity between old ioctl users and newer netlink tooling.

## Risks
The helpers mutate `orig_tscfg` by reference when testing individual modes, so restore correctness depends on the netlink response object being usable after edits. Drivers may legally broaden some RX PTP filters, which is why the RX path accepts a returned filter index greater than the requested one except for `none` and `all`. Missing ioctl or netlink support converts to skip, so partial driver support can reduce coverage.

## Test and Build Signals
Pass criteria are successful kselftest assertions for all advertised timestamp modes and final `ksft_exit()`. Skip signals include `EOPNOTSUPP` from timestamp netlink or ioctl calls. No separate build artifact is produced; the script runs directly as a Python selftest.
