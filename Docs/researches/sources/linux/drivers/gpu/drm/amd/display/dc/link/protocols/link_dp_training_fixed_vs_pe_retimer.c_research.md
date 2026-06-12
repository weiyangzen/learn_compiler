# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.c

## Purpose
Implements a non-standard 8b/10b DP training sequence for an embedded fixed VS/PE retimer. The file isolates vendor-specific retimer command sequences from normal DP training.

## Important APIs/Data Structures
- `dp_perform_fixed_vs_pe_training_sequence()` is the main retimer training entry point.
- `dp_fixed_vs_pe_set_retimer_lane_settings()` forces retimer voltage swing and pre-emphasis values.
- `dp_fixed_vs_pe_read_lane_adjust()` reads DPRX-requested VS/PE through vendor-specific retimer commands.
- Uses standard `struct link_training_settings`, `union dpcd_training_lane`, `union lane_status`, `union lane_adjust`, `union down_spread_ctrl`, and `union lane_count_set`.

## Control Flow
The helper read/write functions send vendor command bytes through `link_configure_fixed_vs_pe_retimer()` and `link_query_fixed_vs_pe_retimer()`. The non-transparent path mostly delegates each LTTPR/DPRX hop to the normal 8b/10b CR/EQ helpers after forcing a minimum CR interval and optionally toggling link rate. The transparent/special path resets lane settings, enables retimer intercept, writes DPCD link settings manually, applies link-rate toggling for devices without IEEE OUI, sends additional retimer configuration commands, then runs custom CR and EQ loops that update both hardware/DPCD and retimer VS/PE settings.

## Dependencies
- Includes `link_dp_training_fixed_vs_pe_retimer.h`, normal 8b/10b training, DPCD, DP PHY/capability helpers, and `link_ddc.h`.
- Uses DDC retimer access helpers rather than plain DPCD for vendor state.

## Integration Points
- Reuses normal 8b/10b phase helpers when LTTPR non-transparent mode is selected.
- Integrates with `link->vendor_specific_lttpr_link_rate_wa` and debug delay configuration.
- Shares returned `enum link_training_result` values with normal DP fallback logic.

## Risks
- The sequence depends on literal vendor command payloads and precise ordering; small changes can break specific retimer hardware.
- Link-rate toggling and intercept enable/disable are workaround-heavy and platform-stateful.
- Some DPCD helper return values are not checked in the custom CR/EQ loops, so hardware failures can be reported only indirectly through lane status.
- Only 8b/10b encoding is asserted as supported.

## Test/Build Signals
- No unit tests are present.
- Build coverage validates access to retimer/DDC helpers and standard DP training symbols.
- Runtime validation requires fixed-VS/PE retimer hardware, successful CR/EQ, and absence of fallback loops or link loss.
