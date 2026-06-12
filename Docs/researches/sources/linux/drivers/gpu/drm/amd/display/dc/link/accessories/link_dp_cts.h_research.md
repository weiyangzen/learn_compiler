# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.h

## Purpose
- Declares DisplayPort compliance-test and preferred-training helper APIs used by link management code.
- Provides the public surface for automated DP test handling, test-pattern programming, and caller-provided preferred link/training settings.

## Important APIs/Data Structures
- `dp_handle_automated_test(struct dc_link *link)` handles DPCD-driven compliance requests from a DP receiver/test fixture.
- `dp_set_test_pattern()` programs PHY or controller test patterns, optional color space, optional training settings, and custom pattern bytes.
- `dp_set_preferred_link_settings()` stores and optionally applies preferred lane count/link rate settings.
- `dp_set_preferred_training_settings()` stores link-training overrides and optionally triggers immediate retraining.
- The prototypes depend on `enum dp_test_pattern`, `enum dp_test_pattern_color_space`, `struct link_training_settings`, `struct dc_link_settings`, and `struct dc_link_training_overrides` from link service headers.

## Control Flow
- No runtime logic is present in the header; it lets link detection, debugfs, compliance, or test harness code call into `link_dp_cts.c`.
- `dp_set_preferred_training_settings()` layers on `dp_set_preferred_link_settings()` when immediate retraining is requested by the implementation.

## Dependencies
- Includes `link_service.h` for `struct dc`, `struct dc_link`, DP enums, and training/link setting types.
- Requires `link_dp_cts.o` to be built via `LINK_ACCESSORIES` in `dc/link/Makefile`.

## Integration Points
- Used by DP compliance automation and by debug/control paths that force link settings or test patterns.
- Bridges generic link service code to lower-level DPCD, PHY, HWSS, and resource-update routines implemented elsewhere.

## Risks
- The API accepts raw custom pattern pointers and sizes; callers must supply pattern data matching the selected DP test pattern.
- Immediate retraining can affect live streams, so callers must understand DPMS and stream state before invoking preferred-setting APIs.
- Prototype drift with the implementation or underlying type changes produces build failures.

## Test/Build Signals
- Successful build of link accessories validates declarations and dependent type visibility.
- Runtime signals include acknowledged DP automated tests, visible PHY/controller test patterns, and retraining to requested preferred settings.
