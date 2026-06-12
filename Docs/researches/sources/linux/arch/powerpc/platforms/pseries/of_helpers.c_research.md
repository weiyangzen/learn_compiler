# Research: sources/linux/arch/powerpc/platforms/pseries/of_helpers.c

## Purpose
Provides small helper routines for pSeries OF/device-tree manipulation: deriving a parent node from a full path and parsing encoded DRC information cells from OF properties.

## Important APIs/data structures
- `pseries_of_derive_parent(const char *path)`.
- `of_read_drc_info_cell(struct property **prop, const __be32 **curval, struct of_drc_info *data)`.
- Uses `struct of_drc_info` from the OF subsystem.

## Control flow
- `pseries_of_derive_parent()` rejects `/`, trims the final path component with `kbasename()`, duplicates the parent substring when needed, looks the node up with `of_find_node_by_path()`, and returns either the node or an error pointer.
- `of_read_drc_info_cell()` walks the mixed string/u32 encoding inside a property:
  - reads DRC type and name-prefix strings;
  - reads start index, suffix start, sequential count, increment, and power domain;
  - advances `*curval` to the next entry and computes `last_drc_index`.

## Dependencies
- Generic OF helpers such as `of_find_node_by_path`, `of_prop_next_string`, and `of_prop_next_u32`.
- Kernel string/allocation helpers.

## Integration points
- Supports pSeries hotplug/mobility/DLPAR code that needs to parse encoded DRC metadata or derive parent nodes from firmware paths.
- `of_read_drc_info_cell()` is exported for use outside this file.

## Risks
- Parsing assumes the property encoding is well-formed; malformed mixed string/u32 layouts return `-EINVAL`.
- Parent derivation depends on path canonical form and explicitly rejects the root path.

## Test/build signals
- Very small helper file; correctness is mostly exercised indirectly by DLPAR and mobility flows that consume DRC encodings.
