# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.h

## Purpose
Declares the vendor-specific fixed VS/PE retimer link-training entry point and retimer lane-setting helpers.

## Important APIs/Data Structures
- `dp_perform_fixed_vs_pe_training_sequence()` runs the specialized training flow.
- `dp_fixed_vs_pe_set_retimer_lane_settings()` writes forced VS/PE values to the retimer.
- `dp_fixed_vs_pe_read_lane_adjust()` reads DPRX lane-adjust requests through the retimer path.
- Uses `union dpcd_training_lane[LANE_COUNT_DP_MAX]`.

## Control Flow
The header contains no executable logic. It establishes a small API surface so generic training code can invoke the specialized sequence and so lane-setting code can call the retimer-specific adapters.

## Dependencies
- Includes `link_dp_training.h` for common DP structures, lane constants, and result enums.

## Integration Points
- Bridges the fixed VS/PE implementation with the normal DP training dispatcher.
- The lane helpers are intended to substitute for standard DPCD lane-adjust operations when retimer hardware intercepts those values.

## Risks
- The API assumes all callers understand fixed VS/PE retimer semantics; using it on normal DP links would issue inappropriate vendor commands.
- Lane count must match the caller's active DP lane configuration to avoid packing invalid VS/PE fields.

## Test/Build Signals
- Compile-time validation ensures the retimer implementation and call sites agree on signatures.
- Hardware-specific runtime validation is required because the header only exposes vendor-specific operations.
