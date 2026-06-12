# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pppcielanes.c

## Purpose
`pppcielanes.c` provides the small PCIe lane-width conversion helpers used by AMD PowerPlay table processing and hardware-manager code. It translates between a physical lane count and the encoded lane-width values used by older Radeon/AtomBIOS-style power tables.

## Important APIs/data structures
- `encode_pcie_lane_width(uint32_t num_lanes)` returns the encoded lane-width selector for a physical lane count.
- `decode_pcie_lane_width(uint32_t num_lanes)` returns a physical lane count for an encoded selector.
- `pp_r600_encode_lanes[]` maps indexes `0..16` to encoded values; unsupported counts map to `0`.
- `pp_r600_decoded_lanes[8]` maps encoded selectors to lane counts, with selector `0` and selector `6` both decoding to `16`.

## Control flow
Both public functions are direct table lookups with no validation, locking, allocation, or hardware access. The file has no initialization path; callers are expected to pass values within the backing array ranges.

## Dependencies
The file includes Linux integer types, AtomBIOS headers, and `pppcielanes.h`. The AtomBIOS headers are not actively referenced by the function bodies, but keep the helper in the same build context as the PowerPlay table consumers.

## Integration points
The exported helpers are declared in `pppcielanes.h` and are intended for code that needs to convert PowerPlay PCIe lane fields before writing SMC state or reporting power states. Within this file subset, the v1.0 table parser has PCIe lane table records, but it copies raw values rather than calling these helpers.

## Risks
The main risk is unchecked indexing: `encode_pcie_lane_width()` is only safe for `num_lanes <= 16`, and `decode_pcie_lane_width()` is only safe for encoded values below `8`. Unsupported lane counts encode as `0`, which is also a meaningful decoded selector for x16, so callers must know whether `0` means unsupported or encoded x16 in their context.

## Test/build signals
Build coverage should catch missing declarations or type issues through users of `pppcielanes.h`. Functional validation is best done with a tiny table-driven check for supported lane counts `1, 2, 4, 8, 12, 16` and boundary tests that confirm callers never pass out-of-range indexes.
