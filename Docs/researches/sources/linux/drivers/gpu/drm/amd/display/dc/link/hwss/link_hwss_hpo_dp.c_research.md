# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.c

## Purpose
Implements the HWSS backend for HPO DP, used by DP 2.0/128b-132b paths. It programs HPO stream/link encoders, payload allocation tables, throttled VCP size, hblank symbol width, and DP audio.

## Important APIs/Data Structures
- Exports HPO stream/link/audio helpers and `get_hpo_dp_link_hwss()`.
- Defines static `hpo_dp_link_hwss`, with HPO-specific stream setup/reset/attribute, link output disable, audio hooks, and extended DP hooks.
- Uses `struct hpo_dp_stream_encoder`, `struct hpo_dp_link_encoder`, `struct fixed31_32`, `struct dc_link_settings`, and `struct link_mst_stream_allocation_table`.

## Control Flow
- Stream encoder setup enables the HPO stream encoder and maps it to the HPO link encoder.
- Attribute setup programs timing, color space, VSC colorimetry, and DSC flag, then emits a DP trace event.
- Link output enable gates the SYMCLK32 root clock if supported, then enables HPO link PHY using the DIO link encoder transmitter/HPD source.
- Link output disable disables the link and PHY, then ungates the clock.
- Throttled VCP size and hblank minimum symbol width compute/program link-level allocation constraints for SST/MST payload handling.

## Dependencies
- Includes `link_hwss_hpo_dp.h`, `dm_helpers.h`, `core_types.h`, `dccg.h`, and `clk_mgr.h`.
- Depends on HPO encoder callback tables, DCCG clock gating callbacks, link service bandwidth calculation, and DP trace service.

## Integration Points
- DPMS payload allocation calls the extended HPO hooks for DP 2.0 SST/MST payload updates.
- HPO fixed retimer HWSS reuses most of this file's helpers and replaces only retimer-sensitive hooks.
- `can_use_hpo_dp_link_hwss()` selects this backend when `link_res->hpo_dp_link_enc` exists.

## Risks
- HPO link enable assumes `link->link_enc` is available for transmitter and HPD source even though the HPO resource is separate.
- Hblank width calculation silently programs zero if link bandwidth is zero.
- Header declares `set_hpo_dp_hblank_min_symbol_width` twice; build tolerates identical prototypes, but it signals maintenance debt.

## Test/Build Signals
- Build coverage should include DP 2.0/HPO encoder objects and DCCG callback availability.
- Runtime signals include DP 2.0 SST/MST bring-up, payload slot programming, hblank symbol width updates, audio enable/disable, and link disable clock gating.
