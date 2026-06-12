# Research: sources/linux/drivers/gpu/drm/amd/include/discovery.h

## Purpose

This header defines packed firmware table schemas used by AMDGPU IP discovery. The structures describe binary table headers, per-die IP block listings, graphics-core capabilities, harvest information, VCN capabilities, MALL data, and NPS address ranges.

## Important APIs/Data Structures

- Constants such as `BINARY_SIGNATURE`, `DISCOVERY_TABLE_SIGNATURE`, `GC_TABLE_ID`, `HARVEST_TABLE_SIGNATURE`, `VCN_INFO_TABLE_ID`, `MALL_INFO_TABLE_ID`, and `NPS_INFO_TABLE_ID` identify table kinds.
- `enum table` indexes the discovery binary table list.
- `struct table_info`, `binary_header`, and `binary_header_v2` describe the top-level binary layout, checksums, sizes, and table offsets.
- `ip_discovery_header`, `die_info`, `die_header`, `ip`, `ip_v3`, `ip_v4`, and `ip_structure` describe per-die IP entries and base-address arrays.
- `gpu_info_header` and `gc_info_v1_0` through `gc_info_v2_1` carry graphics topology and cache/capacity metadata.
- `harvest_table`, `mall_info_v1_0`, `mall_info_v2_0`, `vcn_info_v1_0`, and `nps_info_v1_0` define auxiliary firmware tables.

## Control Flow

There is no executable control flow in this header. Driver parsing code reads a discovery binary, validates signatures/checksums/sizes, selects the table version, then casts byte ranges to the matching packed structures. Flexible arrays and versioned structs let callers walk variable-length IP and table data.

## Dependencies

The file depends on fixed-width integer types, compiler support for packed layout pragmas, `DECLARE_FLEX_ARRAY`, and `__counted_by`. It also contains endian-sensitive bitfield layout for harvest/subrevision/variant fields.

## Integration Points

AMDGPU discovery code uses these schemas to enumerate hardware IPs, determine per-block versions and base addresses, detect harvested instances, and derive GC, VCN, MALL, and NPS capabilities. The parsed data feeds ASIC setup, register base selection, feature gating, RAS/topology reporting, and multimedia capability exposure.

## Risks

This is a firmware ABI: padding, packing, endian bitfields, version selection, and flexible-array sizing must match the binary exactly. Incorrect size validation can overrun table data. Misinterpreting 32-bit versus 64-bit `ip_v4` base addresses can direct register access to the wrong address. New table versions require explicit parser support.

## Test/Build Signals

Build signal: consumers must compile with the kernel macros used by flexible arrays and counted arrays. Static signal: packed structure sizes should match firmware documentation for each version. Runtime signal: discovery should validate signatures and enumerate expected IP blocks, dies, base addresses, harvest entries, and GC/VCN capabilities on supported AMD GPUs.
