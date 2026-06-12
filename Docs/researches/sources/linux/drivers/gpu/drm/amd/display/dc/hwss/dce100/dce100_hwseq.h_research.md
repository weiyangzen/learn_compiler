# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce100/dce100_hwseq.h

## Purpose
This header declares the DCE 10.0 hardware sequencer specialization APIs. It is the public interface for constructing DCE100 HWSEQ behavior, bandwidth hooks, display power gating, and surface DCC/tiling reset.

## Important APIs/Data Structures
The prototypes are `dce100_hw_sequencer_construct`, `dce100_prepare_bandwidth`, `dce100_optimize_bandwidth`, `dce100_enable_display_power_gating`, and `dce100_reset_surface_dcc_and_tiling`. The file forward-declares `struct dc` and `struct dc_state` and relies on included definitions for `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_bios`, and `enum pipe_gating_control`.

## Control Flow
No executable logic is present. Control flow is established by `dce100_hwseq.c`, which installs these functions into the display core HWSEQ/HWSS function tables.

## Dependencies
It includes `core_types.h` and `hw_sequencer_private.h`. Those provide the pipe, plane, BIOS, and pipe-gating types required by the function declarations.

## Integration Points
The constructor is called by DCE100 resource setup. Bandwidth functions integrate with the HWSS prepare/optimize lifecycle. Power gating integrates with BIOS services. The reset helper integrates with plane/memory-input flows that need to disable DCC and optionally clear tiling.

## Risks
This header exposes generation-specific behavior but does not encode preconditions. Callers must provide valid `dc`, `dc_state`, `dc_bios`, `pipe_ctx`, and `plane_state` objects. Incorrect use of the reset helper can force a flip at the wrong time.

## Test/Build Signals
Compilation of DCE100 resource and HWSEQ code should validate all prototypes. Runtime validation should cover constructor installation, bandwidth prepare/optimize calls, display power-gating transitions, and surface reset behavior on DCE10-class hardware.
