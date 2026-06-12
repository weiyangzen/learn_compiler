# Research: sources/linux/drivers/gpu/drm/gma500/cdv_intel_dp.c

## Purpose
This file implements Cedarview DisplayPort and embedded DisplayPort support, including legacy AUX-over-I2C, native AUX transactions, DPCD probing, link bandwidth/lane selection, link training, eDP panel power sequencing, connector properties, and DP/eDP connector creation.

## Important APIs/Data Structures
The main public entry point is `cdv_intel_dp_init()`, and `cdv_intel_dp_set_m_n()` is called by Cedarview CRTC mode setting. `struct cdv_intel_dp` stores output register, DP control value, link configuration, DPCD, lane/link parameters, AUX I2C adapter, training state, eDP timing delays, panel fixed mode, and audio/color state. `struct i2c_algo_dp_aux_data` implements old-style I2C-over-AUX plumbing.

## Control Flow
Initialization allocates connector/encoder/private state, chooses DP versus eDP using VBT child devices for DP_C, initializes DRM objects, assigns DDI selection, disables DP clock gating, registers the AUX I2C adapter, attaches audio/color properties, and for eDP reads panel power delays and DPCD under forced VDD. Detection reads DPCD over AUX, optionally reads EDID for audio, and toggles eDP VDD around probing. Mode fixup chooses link bandwidth and lane count that can carry the requested pixel clock, or forces maximum eDP link settings. Mode set builds the DP register image and link configuration. Prepare/commit and DPMS run sink power, link down, link training, panel power, and backlight sequencing.

## Dependencies
Depends on DRM DP helper constants, DRM EDID helpers, DRM simple encoder, Linux I2C core, GMA connector/encoder wrappers, backlight helpers, Cedarview register definitions, and common display/power helpers.

## Integration Points
`cdv_output_init()` calls this when DP_B or DP_C detect bits are present next to HDMI. `cdv_intel_display.c` calls `cdv_intel_dp_set_m_n()` during CRTC mode set. `cdv_device.c` supplies force-audio and Broadcast RGB properties consumed by this connector.

## Risks
The file explicitly notes it uses an old DP AUX helper model. AUX polling loops can busy-wait on hardware status. eDP init destroys partially initialized DRM objects on failed DPCD reads and then jumps to allocation cleanup, making lifetime changes risky. Link training and voltage/pre-emphasis tables are Cedarview-specific and hardcoded. Property changes force a full helper mode set when a CRTC is active.

## Test/Build Signals
Runtime tests should cover DP hotplug, DPCD read failures, EDID reads over AUX, force-audio and Broadcast RGB property changes, link training at 1/2/4 lanes and 1.62/2.7 Gbps, eDP panel power/backlight sequencing, and suspend/resume after active DP/eDP modes.
