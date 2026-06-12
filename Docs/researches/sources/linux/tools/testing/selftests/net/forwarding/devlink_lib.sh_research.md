# Research: sources/linux/tools/testing/selftests/net/forwarding/devlink_lib.sh

## Purpose
This library provides common devlink helpers for forwarding selftests. It discovers a devlink device, performs feature sanity checks, and exposes functions for resources, shared-buffer pools, traps, trap groups, policers, ports, and size queries.

## Important APIs and Data Structures
The file sets `ksft_skip=4`, derives `DEVLINK_DEV` from `NETIFS[p1]` or validates a provided value, and stores saved state in associative array `DEVLINK_ORIG`. Resource helpers include `devlink_resource_get`, `devlink_resource_size_get`, `devlink_resource_size_set`, `devlink_resource_occ_get`, and `devlink_reload`. Shared-buffer helpers save, set, and restore port pool thresholds, pool size/thtype, and TC bindings. Trap helpers read and set trap actions, stats, groups, metadata, policers, and CPU ports.

## Control Flow
The top-level code validates that a PCI devlink device exists and that iproute2 supports resource, trap, and device info commands. Callers then invoke library functions. Save/set/restore helpers preserve original shared-buffer state explicitly. Trap test helpers perform counter idle checks before and after traffic or action changes and use `check_err`/`check_fail` from the caller's test framework.

## Dependencies
It requires `devlink`, `jq`, `lspci`, `udevadm`, and `check_err`-style functions from `lib.sh` when assertions are used.

## Integration Points
This is a shared support file for hardware-offload and devlink trap/resource tests in the forwarding suite.

## Risks
The discovery path assumes PCI devices and JSON schema stability. Some helpers reference caller-provided variables or functions, so sourcing order matters. Restore calls warn rather than fail when save state is missing.

## Test/Build Signals
Successful sourcing means a usable devlink device and iproute2 feature set were found. Individual helper success signals stable devlink resource/trap accounting and state mutation.
