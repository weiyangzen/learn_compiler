# Research: sources/linux/drivers/gpu/drm/amd/display/include/bios_parser_types.h

## Purpose
Defines BIOS parser command/result types and parameter structures for encoder, transmitter, CRTC timing, pixel clock, spread spectrum, connector capabilities, and SoC bounding-box data.

## Important APIs/Data Structures
Important enums include `as_signal_type`, `bp_result`, encoder/transmitter/external encoder control actions, pipe/LVTMA actions, and `bp_dce_clock_type`. Key structs include `bp_encoder_control`, `bp_external_encoder_control`, `bp_crtc_source_select`, `bp_transmitter_control`, `bp_hw_crtc_timing_parameters`, `bp_adjust_pixel_clock_parameters`, `bp_pixel_clock_parameters`, `bp_set_dce_clock_parameters`, `bp_spread_spectrum_parameters`, `bp_encoder_cap_info`, and `bp_connector_speed_cap_info`.

## Control Flow
This header contains no executable flow. It defines the inputs and outputs for BIOS parser command table calls and capability queries.

## Dependencies
Includes `dm_services.h`, `signal_types.h`, `grph_object_ctrl_defs.h`, `gpio_types.h`, and `link_service_types.h`. It references display engine, transmitter, controller, color, lane, clock-source, HPD, HPO, graphics object, and link-rate types.

## Integration Points
BIOS parser implementations and display hardware sequencing code exchange these structures when enabling encoders/transmitters, programming pixel clocks, selecting CRTC sources, reading connector caps, and applying spread spectrum.

## Risks
Many enum values are direct VBIOS translations, so changing them can break command table ABI. Several nested bitfields encode hardware flags; packing and naming must stay stable. Unit conventions vary between KHz, 100 Hz, 100 ns, and Hz.

## Test/Build Signals
Build signals include dependent type availability and bitfield syntax. Runtime signals include successful BIOS table execution for encoder/transmitter actions, correct pixel-clock adjustment, stable spread-spectrum configuration, and accurate connector/link capability reporting.
