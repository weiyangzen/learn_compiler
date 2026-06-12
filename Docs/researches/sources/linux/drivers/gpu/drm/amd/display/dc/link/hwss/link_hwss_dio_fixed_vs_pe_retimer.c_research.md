# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.c

## Purpose
Adds a DIO HWSS variant for links behind a fixed VS/PE retimer. It reuses the base DIO stream/audio/MST behavior but wraps DP output and test pattern programming with vendor LTTPR/retimer configuration sequences.

## Important APIs/Data Structures
- Exports `dp_dio_fixed_vs_pe_retimer_lane_cfg_to_hw_cfg`, `dp_dio_fixed_vs_pe_retimer_exit_manual_automation`, `enable_dio_fixed_vs_pe_retimer_program_4lane_output`, `requires_fixed_vs_pe_retimer_dio_link_hwss`, and `get_dio_fixed_vs_pe_retimer_link_hwss`.
- Defines static `dio_fixed_vs_pe_retimer_link_hwss`, a `struct link_hwss` using base DIO hooks plus retimer-specific `enable_dp_link_output` and `set_dp_link_test_pattern`.
- Uses `struct encoder_set_dp_phy_pattern_param`, `struct dc_lane_settings`, and `link->chip_caps` fixed retimer capability bits.

## Control Flow
- Lane configuration maps four-lane links to `0xF2` and others to `0x12`, with a TODO for USB-C orientation.
- Exit-manual-automation writes a fixed sequence of vendor payloads through `link_srv->configure_fixed_vs_pe_retimer`.
- Test pattern override only handles 128b/132b links and specific patterns (`80BIT_CUSTOM` matching a hard-coded pattern and `D102`); otherwise it deprograms prior overrides and falls back to base DIO programming.
- Four-lane output pre-programs retimer vendor registers before calling `enable_dio_dp_link_output`.

## Dependencies
- Includes base DIO HWSS, fixed retimer header, and `link_enc_cfg.h`.
- Depends on DPCD LTTPR coding capability, current/pending test pattern state, DDC access, and the link service retimer configuration callback.

## Integration Points
- Selected when `requires_fixed_vs_pe_retimer_dio_link_hwss()` detects `AMD_EXT_DISPLAY_PATH_CAPS__DP_FIXED_VS_EN`.
- HPO fixed retimer code reuses the DIO retimer lane config and four-lane programming helpers.
- DP compliance/test-pattern paths call into this through the HWSS vtable.

## Risks
- Vendor byte sequences are hard-coded; incorrect sequence order or lane/orientation assumptions can break retimer training or test modes.
- `set_dio_fixed_vs_pe_retimer_dp_link_test_pattern` falls back through `link_enc` after resolving it, but does not explicitly guard a null encoder before dereference in the fallback path.
- The custom pattern comparison uses the caller-provided `custom_pattern_size`; unexpected sizes could reject valid patterns or compare only a prefix.

## Test/Build Signals
- Build must cover retimer symbols and base DIO linkage.
- Runtime signals include successful DP training on fixed-VS/PE boards, four-lane enable behavior, and DP PHY compliance test patterns on 128b/132b links.
