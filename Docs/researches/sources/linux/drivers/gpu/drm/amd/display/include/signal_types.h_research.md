# Research: sources/linux/drivers/gpu/drm/amd/display/include/signal_types.h

## Purpose
Defines display signal type bit values and inline classifiers for HDMI, DP, eDP, LVDS, DVI, analog RGB, TMDS, audio-capable, and virtual signals.

## Important APIs/data structures
`enum signal_type` includes none, DVI single/dual link, HDMI Type-A, LVDS, RGB, DisplayPort SST, DisplayPort MST, eDP, and virtual. Constants define TMDS min/max pixel clocks. Inline helpers include `signal_type_to_string`, `dc_is_hdmi_signal`, `dc_is_dp_signal`, `dc_is_tmds_signal`, and related classifiers.

## Control flow
Classifiers are simple equality or switch checks. `signal_type_to_string()` maps known enum values to readable strings and defaults to `"Unknown"`.

## Dependencies
Requires `bool` availability from surrounding includes. Otherwise self-contained.

## Integration points
Used by link setup, HDCP mode selection, FreeSync info packet building, audio enablement, encoder programming, and connector capability decisions.

## Risks
Although enum values are bit masks, helper functions treat them as single selected values. Passing combined masks will generally return false or unknown. HDMI is currently only Type-A, so future HDMI-like signals require helper updates.

## Test/build signals
Build failures are unlikely unless bool/types are missing. Runtime validation should cover signal classification for HDMI, DP MST/SST/eDP, DVI, RGB, and virtual paths, especially when selecting HDCP and info packet behavior.
