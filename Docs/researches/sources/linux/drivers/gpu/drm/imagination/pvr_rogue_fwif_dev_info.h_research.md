# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_dev_info.h

## Purpose
This header enumerates firmware-visible device information indices for BRNs, ERNs, and hardware features. It provides compact integer IDs that can be used to exchange capability and workaround presence between host and firmware.

## Important APIs/Data Structures
- `PVR_FW_HAS_BRN_*` enumerates bug-reference workarounds, ending with `PVR_FW_HAS_BRN_MAX`.
- `PVR_FW_HAS_ERN_*` enumerates enhancement-reference flags, ending with `PVR_FW_HAS_ERN_MAX`.
- `PVR_FW_HAS_FEATURE_*` enumerates hardware feature and feature-value indices, ending with `PVR_FW_HAS_FEATURE_MAX`.
- Feature IDs cover firmware processors, compute, virtualization, FBCDC, multicore support, tile sizing, SLC configuration, bus width, TPU controls, watchdogs, workgroup protection, XE architecture flags, and related hardware capabilities.

## Control Flow
There is no executable flow. Consumers use enum values as array indices or feature identifiers when constructing firmware capability tables and deciding which command fields or workarounds are valid.

## Dependencies
The file has no includes beyond its guard. It intentionally defines plain enums without external types.

## Integration Points
The enum values connect feature discovery with firmware command construction. Client command fields in `pvr_rogue_fwif_client.h` frequently mention feature or BRN conditions that correspond to IDs in this header. Stream extension rules in `pvr_rogue_fwif_stream.h` also encode BRN-specific payload presence.

## Risks
- Enum order is likely ABI-sensitive if arrays are indexed by these values. Inserting in the middle can reinterpret existing firmware capability tables.
- Feature names include both booleans and numeric properties; consumers must know whether a given feature has presence-only or value semantics.
- `PVR_FW_HAS_FEATURE_MAX`, `PVR_FW_HAS_BRN_MAX`, and `PVR_FW_HAS_ERN_MAX` must be kept in sync with any added IDs.

## Test/Build Signals
- A build validates enum syntax but not compatibility.
- Capability table size tests should compare arrays against the `*_MAX` values.
- Runtime firmware compatibility checks should verify expected BRN/ERN/feature flags for known BVNCs and command paths gated by those flags.
