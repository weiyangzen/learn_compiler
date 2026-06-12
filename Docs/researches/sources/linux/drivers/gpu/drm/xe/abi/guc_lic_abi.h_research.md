# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_lic_abi.h

## Purpose
This header defines the GuC license binary data ABI, including license file magic, version encoding, and license type enumeration.

## Important APIs/data structures
- `GUC_LIC_MAGIC` identifies a license payload.
- `GUC_LIC_VERSION_MAJOR`, `GUC_LIC_VERSION_MINOR`, and version masks describe supported format versioning.
- `enum guc_lic_type` defines recognized license payload classes.
- `struct guc_lic` contains magic, version, type, size, and variable payload data.

## Control flow
There is no executable logic. A loader validates magic/version/type, reads the size, then passes the data bytes to GuC-related firmware handling.

## Dependencies
The header includes `<linux/types.h>` for fixed-width fields.

## Integration points
It is included by `guc_lfd_abi.h` and participates in GuC loadable firmware data packaging where license blocks may be present.

## Risks
The flexible `data[]` member requires strict bounds checks against the advertised size. License type and version values are external file ABI and must not be changed without coordinating loaders and firmware.

## Test/build signals
Build coverage comes from LFD or license parsers. Runtime signals include successful magic/version validation and rejection of malformed or unsupported license payloads.
