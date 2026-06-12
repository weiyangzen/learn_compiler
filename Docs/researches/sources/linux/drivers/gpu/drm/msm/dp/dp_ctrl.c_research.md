# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_ctrl.c

## Purpose
`dp_ctrl.c` is the MSM DisplayPort controller implementation. It controls DP hardware reset, interrupts, core/link/pixel clocks, PHY configuration, link training, source timing/TU/MSA setup, stream enable/disable, panel self refresh, compliance test patterns, sink-request handling, and controller object construction.

## Important APIs/Data Structures
The private `struct msm_dp_ctrl_private` embeds public `struct msm_dp_ctrl` and stores DRM/device pointers, AUX, panel, link, AHB/link MMIO bases, PHY, core/link clock bulk arrays, pixel clock, PHY options, IRQ completions, hardware revision, and clock-state booleans. Public APIs include `msm_dp_ctrl_get()`, `msm_dp_ctrl_reset()`, `msm_dp_ctrl_on_link()`, `msm_dp_ctrl_on_stream()`, off variants, PSR config/set, PHY init/exit, core clock enable/disable, IRQ enable/disable, ISR, sink-request handling, and idle push. TU calculation uses `struct msm_dp_tu_calc_input`, `struct msm_dp_vc_tu_mapping_table`, and private `struct tu_algo_data`.

## Control Flow
Object creation allocates controller state, configures OPP clock naming/table, initializes completions, stores dependencies, and obtains clocks. Link bring-up enables core clocks, chooses link rate/lane count from panel or compliance request, configures PHY and link clocks, enables the mainlink, and runs link training. Training programs sink DPCD lane/rate settings, downspread/coding/ASSR, trains LTTPRs from farthest to nearest, then trains the DPRX using clock-recovery and channel-equalization phases with voltage/pre-emphasis updates and rate/lane fallback. Stream bring-up ensures link clocks, sets/enables pixel clock, optionally retrains, clears training pattern, programs source parameters, MSA, DSC DTO clearing, transfer units, sends video, and waits for video-ready completion. Off paths disable VSC SDP/mainlink, pixel/link clocks, OPP rate, and PHY power as appropriate. ISR handles PSR, video-ready, idle-pattern, and AUX interrupts.

## Dependencies
The file depends on Linux clocks, completions, delays, iopoll, PHY/DP PHY options, PM OPP, rational approximation, and string choice helpers. DRM dependencies include DP helper DPCD/link-training utilities, fixed-point math, device/logging. Internal dependencies include `dp_reg.h`, `dp_ctrl.h`, `dp_link.h`, `dp_panel` functions, AUX, and link compliance helpers.

## Integration Points
DP display code calls controller lifecycle functions during hotplug, modeset enable/disable, suspend/resume, PSR, and compliance handling. The AUX adapter is used for all DPCD operations and receives AUX interrupts through the controller ISR. The panel module supplies DPCD, timing, link info, PSR caps, and timing programming. The link module supplies sink requests, lane mapping, test parameters, voltage/pre-emphasis adjustment, and colorimetry/test responses.

## Risks
This file has many hardware sequencing risks: clocks must be enabled before MMIO access, PHY power and OPP rates must match link rate, training pattern state must be cleared at the right time, and fallback logic must not leave stale link parameters. TU calculation is complex fixed-point arithmetic with brute-force boundary moderation; small changes can break high-resolution modes. PSR waits can time out and attempts recovery by sending exit. Several helper calls ignore return values in non-critical paths, so failures may surface later as link/stream failures. Optional OPP table handling logs errors even when optional table add fails.

## Test/Build Signals
Runtime validation should cover link training at RBR/HBR/HBR2/HBR3, lane fallback, LTTPR paths, YUV420 and wide-bus pixel-rate halving, forced retrain, stream video-ready completion, idle pattern completion, PSR entry/exit, compliance PHY patterns, and clean off/on cycles. Build coverage requires DP helper APIs, PHY DP options, PM OPP, and all referenced DP register fields.
