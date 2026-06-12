# Research: sources/linux/tools/net/ynl/tests/devlink.c

## Purpose

`devlink.c` is a kselftest exercising generated YNL bindings for the devlink family. It verifies basic device dump and per-device info retrieval.

## Important APIs and Data Structures

The fixture stores `struct ynl_sock *ys`. It uses `ynl_devlink_family`, `devlink_get_dump()`, `devlink_info_get_req_alloc()`, setters for bus and device names, `devlink_info_get()`, list iteration with `ynl_dump_foreach`, and generated free helpers.

## Control Flow

Fixture setup creates a devlink YNL socket and teardown destroys it. The `dump` test dumps devices, skips if empty, then asserts bus and device names are present. The `info` test dumps devices, builds an info request for each device, calls `devlink_info_get()`, checks driver name presence, and prints running firmware versions when present.

## Dependencies

The test depends on libynl, `devlink-user.h`, and kselftest harness macros. The shell wrapper supplies a netdevsim-backed environment.

## Integration Points

`devlink.sh` runs this binary after `ynl_nsim_lib.sh` sets up `nsim0`. The Makefile builds it as a generated test file linked against generated protocols.

## Risks

The test skips cleanly when no devlink entries exist, so it may not catch regressions in empty environments. It assumes returned entries expose bus and dev names and that info queries succeed for every dumped device.

## Test and Build Signals

Success is fixture socket creation, non-null dump and info responses, valid name fields, printed device/driver data, and kselftest pass status.
