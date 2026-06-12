# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_dpms.h

## Purpose
Declares link DPMS, blanking, MST payload, DSC, and SST time-slot APIs.

## Important APIs/Data Structures
- Declares `link_set_dpms_on`, `link_set_dpms_off`, `link_resume`, DP/eDP blanking helpers, master pipe lookup, `link_increase_mst_payload`, `link_reduce_mst_payload`, DSC PPS/enable/update helpers, and `link_calculate_sst_avg_time_slots_per_mtp`.
- Includes `link_service_types.h`.
- Uses `struct dc`, `struct dc_link`, `struct dc_state`, `struct pipe_ctx`, `struct fixed31_32`, and `struct dc_stream_state`.

## Control Flow
- No runtime control flow; behavior is implemented in `link_dpms.c`.

## Dependencies
- Consumers must pass master pipe contexts for DPMS on/off and valid stream/link state for payload and DSC functions.
- Registered into the link service by `link_factory.c`.

## Integration Points
- Provides DPMS category APIs used by commit, hotplug, and detection sequences.
- Validation and HWSS code indirectly interact through these exported routines.

## Risks
- Some functions mutate hardware and software link state substantially; using them outside intended commit sequencing can desynchronize state.
- MST payload APIs take requested bandwidth in kbps and expect the caller to coordinate DRM MST state.

## Test/Build Signals
- Compile success validates exported signatures.
- Functional tests should cover DPMS transitions, MST payload changes, and DSC packet updates.
