# Research: sources/linux/drivers/gpu/drm/amd/include/amd_pcie_helpers.h

## Purpose

This header provides inline helper functions for selecting supported PCIe generation and lane-width settings from AMDGPU capability masks. It turns requested PowerPlay PCIe states into values that should be legal for the advertised platform/ASIC capabilities.

## Important APIs/Data Structures

- `is_pcie_gen3_supported()` and `is_pcie_gen2_supported()` test platform speed-capability bits.
- `get_pcie_gen_support()` accepts a combined link-speed capability word and a requested `ns_pcie_gen`, returning `PP_PCIEGen1`, `PP_PCIEGen2`, or `PP_PCIEGen3`.
- `get_pcie_lane_support()` accepts a lane-width capability mask and requested lane count, returning the requested lane count, a direct single-mask width, or the nearest supported fallback.
- The helpers rely on constants from `amd_pcie.h` and PowerPlay generation constants such as `PP_PCIEGen1`.

## Control Flow

- Speed selection first splits the combined capability word into ASIC and system portions.
- If the ASIC portion exactly matches a single Gen1/Gen2/Gen3 bit, that generation is returned immediately.
- Otherwise, platform Gen3 is honored only when the requested state is Gen3; platform Gen2 is chosen when requested Gen2 or Gen3 and Gen2 is supported; Gen1 is the fallback.
- Lane selection handles zero and single-width masks with direct switch cases. For multi-bit masks, it locates the requested lane count in `{1, 2, 4, 8, 12, 16, 32}`, prefers the requested width if supported, otherwise scans downward for a smaller supported width, then upward for a larger supported width.

## Dependencies

- Includes `amd_pcie.h`.
- Uses `uint32_t`, `uint16_t`, `bool`, and `pr_err`, which must be available from the surrounding kernel include context.
- Uses `PP_PCIEGen1`, `PP_PCIEGen2`, and `PP_PCIEGen3` from AMDGPU/PowerPlay headers included by consumers.

## Integration Points

- PCIe DPM state construction can call `get_pcie_gen_support()` to clamp a requested new state to supported generations.
- Lane-width switching code can call `get_pcie_lane_support()` before programming a requested maximum lane width.
- The helpers encode a common policy for platform-vs-ASIC capabilities so multiple power-management paths do not duplicate selection logic.

## Risks

- `get_pcie_gen_support()` switch cases only match an ASIC capability word containing exactly one generation bit. Multi-bit ASIC capability masks fall through to platform-only logic.
- The helper only returns up to Gen3 even though `amd_pcie.h` defines Gen4 and Gen5 masks.
- The lane helper's upward-search failure check uses `if (j > 7)` after a `j < 7` loop; after exhausting the loop `j` equals `7`, so the error message condition is unreachable.
- If `ns_pcie_lanes` is not one of the hard-coded lane counts, the default path leaves the request unchanged.

## Test/Build Signals

- Build signal: consumers must include the PowerPlay generation definitions and kernel types before using this header.
- Unit signal: requested Gen3 with only Gen2 platform support should return `PP_PCIEGen2`, while unsupported requests should fall back to `PP_PCIEGen1`.
- Unit signal: lane requests should stay unchanged when supported, fall back to the next lower supported width when available, or use the next higher width when no lower width exists.
- Failure signal: unexpected `No valid PCIE lane width reported` logs indicate zero lane capability data reaching the helper.
