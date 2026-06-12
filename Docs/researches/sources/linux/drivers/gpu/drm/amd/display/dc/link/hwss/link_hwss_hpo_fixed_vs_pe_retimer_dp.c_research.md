# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.c

## Purpose
Implements the HPO DP HWSS variant for fixed VS/PE retimer links. It reuses base HPO DP functionality but adds vendor retimer programming for square-wave test patterns, FFE settings, and four-lane output setup.

## Important APIs/Data Structures
- Defines static `hpo_fixed_vs_pe_retimer_dp_link_hwss`.
- Exports `requires_fixed_vs_pe_retimer_hpo_link_hwss()` and `get_hpo_fixed_vs_pe_retimer_dp_link_hwss()`.
- Uses retimer helpers from the DIO fixed retimer implementation, HPO encoder callbacks, `struct dc_lane_settings`, and `struct encoder_set_dp_phy_pattern_param`.

## Control Flow
- FFE programming maps lane preset levels through a 16-entry vendor table, applies no-deemphasis/no-preshoot masks, and writes five vendor retimer payloads.
- Square pattern override first sets the source to PRBS31 through base HPO HWSS, then writes the retimer override sequence, with lane-count-specific writes for four-lane links.
- Non-square patterns deprogram previous overrides and fall back to normal HPO encoder test pattern programming.
- Lane settings avoid changing source HW FFE during PHY pattern output, but directly program retimer FFE for square-pattern overrides.
- Link output pre-programs fixed retimer four-lane settings before base HPO DP link output.

## Dependencies
- Includes base HPO DP HWSS, HPO fixed retimer header, and DIO fixed retimer helpers.
- Depends on LTTPR 128b/132b support, current/pending test pattern state, DDC retimer write service, and HPO link encoder callbacks.

## Integration Points
- Selected for fixed-VS/PE hardware on HPO/DP2 links.
- Shares requirement predicate with DIO fixed retimer path to keep board detection consistent.
- DP compliance and lane training paths enter this through `struct link_hwss` extended hooks.

## Risks
- Hard-coded retimer byte sequences and a fixed FFE table are sensitive to hardware revision assumptions.
- The 50 ms sleep after most test pattern changes affects timing-sensitive compliance flows.
- Lane settings only program source FFE outside PHY patterns; incorrect `pending_test_pattern` state can route settings to the wrong device.

## Test/Build Signals
- Build must link against base HPO DP and DIO retimer helpers.
- Runtime validation should include DP2 fixed-retimer link training, square-pattern compliance tests, FFE adjustments, and four-lane enable sequences.
