# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_lib_spectrum.sh

## Purpose
This helper library provides Spectrum-1 devlink KVD resource profile and sizing utilities for mlxsw tests.

## Important APIs/Data Structures
It declares `KVD_DEFAULTS`, `KVD_CHILDREN`, `KVDL_CHILDREN`, and `KVD_PROFILES`. Functions include `devlink_sp_resource_minimize`, `devlink_sp_size_kvd_to_default`, `devlink_sp_read_kvd_defaults`, and `devlink_sp_resource_kvd_profile_set`.

## Control Flow
On source, it imports forwarding devlink helpers and `mlxsw_lib.sh`, then exits unless running on Spectrum-1. Tests call `devlink_sp_read_kvd_defaults` before mutation, profile setters to program known KVD layouts, and restore logic during cleanup.

## Dependencies
It depends on devlink resource helpers, `jq`, `devlink_reload`, and Spectrum-1 mlxsw resource names.

## Integration Points
`devlink_resources.sh` and Spectrum-1 `resource_scale.sh` use this library to minimize, maximize, profile, and restore KVD partitions.

## Risks
Hard-coded profile sizes must match driver-supported layouts. Restore depends on defaults being read before any mutation. Unknown profile names are reported via `check_err`.

## Test/Build Signals
Signals are successful devlink resource size writes and reloads, plus restored defaults when cleanup detects changed sizes.
