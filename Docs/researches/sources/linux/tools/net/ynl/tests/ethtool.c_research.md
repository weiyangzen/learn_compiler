# Research: sources/linux/tools/net/ynl/tests/ethtool.c

## Purpose

`ethtool.c` validates generated C bindings for ethtool netlink dump operations, especially channel and ring parameter dumps.

## Important APIs and Data Structures

The fixture owns `struct ynl_sock *ys`. Tests use `ynl_ethtool_family`, `ethtool_channels_get_req_dump`, `ethtool_channels_get_dump()`, `ethtool_rings_get_req_dump`, `ethtool_rings_get_dump()`, generated list free helpers, presence fields, and nested `header` attributes.

## Control Flow

Setup opens an ethtool YNL socket. Each test marks `req._present.header = 1` because ethtool expects an empty header nest in dumps. `channels` dumps channel data, skips if empty, asserts device names and at least one channel count. `rings` dumps ring data, skips if empty, asserts device names and RX or TX ring values.

## Dependencies

The file depends on libynl, `ethtool-user.h`, kselftest harness, and standard network interface headers.

## Integration Points

`ethtool.sh` sets up netdevsim and runs this binary. The Makefile builds it as a test generated file against generated protocol objects.

## Risks

Kernel/device support varies. Empty dumps are skipped, and tests check only selected fields. The required empty header nest is an ethtool-specific contract that can regress if generator presence handling changes.

## Test and Build Signals

Success means socket creation, non-null dumps, non-empty dumps in a prepared environment, valid header device names, present channel/ring counters, and kselftest pass output.
