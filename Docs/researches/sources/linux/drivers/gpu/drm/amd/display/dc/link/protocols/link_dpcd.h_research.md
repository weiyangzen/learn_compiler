# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.h

## Purpose
Declares the core DP DPCD read/write API used by AMD DC link protocol code.

## Important APIs/Data Structures
- `core_link_read_dpcd()` reads a DPCD address range into caller-provided storage.
- `core_link_write_dpcd()` writes caller-provided bytes to a DPCD address range.
- Both functions return `enum dc_status`.

## Control Flow
The header has no executable flow. It establishes the common DPCD access boundary used by training, capability, HPD-adjacent, and eDP panel-control code.

## Dependencies
- Includes `link_service.h` for `struct dc_link` and DC status types.
- Includes `dpcd_defs.h` for DP/DPCD constants consumed by call sites.

## Integration Points
- All listed DP protocol implementations that touch DPCD include this API instead of calling DM helper AUX operations directly.
- Centralizes DPCD transaction policy in the `.c` file.

## Risks
- The API uses raw address, byte pointer, and size values, so callers are responsible for passing valid buffers and correct DPCD widths.
- Because it hides transaction partitioning, callers may assume atomicity for larger ranges that are actually split.

## Test/Build Signals
- Compile-time checks verify function signatures across the DP link stack.
- Runtime validation comes from AUX transaction status and link feature bring-up.
