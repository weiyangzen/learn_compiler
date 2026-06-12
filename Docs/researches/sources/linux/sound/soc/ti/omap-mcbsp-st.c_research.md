# Research: sources/linux/sound/soc/ti/omap-mcbsp-st.c

## Purpose
This file implements McBSP sidetone support for OMAP3-style sidetone hardware. It provides sysfs access to FIR taps, ALSA mixer controls for sidetone enable and per-channel gain, and internal start/stop hooks used by the McBSP DAI driver.

## Important APIs/Data Structures
`struct omap_mcbsp_st_data` stores the sidetone MMIO base, optional interface clock, running/enabled flags, 128 FIR taps, active tap count, and two channel gains. Public internal APIs are `omap_mcbsp_st_init()`, `omap_mcbsp_st_start()`, `omap_mcbsp_st_stop()`, and exported `omap_mcbsp_st_add_controls()`.

## Control Flow
Initialization checks for a `sidetone` memory resource; if absent, sidetone is skipped. If present, it maps registers, gets `ick`, adds the `st_taps` sysfs group, and attaches state to the McBSP. Enabling sidetone sets the enabled flag and starts hardware if the McBSP is reserved. Start writes FIR coefficients and gain values, then enables the McBSP sidetone gate and sidetone core. Stop reverses the enable sequence and restores auto-idle. Mixer controls call get/set helpers under the McBSP spinlock.

## Dependencies
The file depends on `omap-mcbsp-priv.h` for `struct omap_mcbsp`, register helpers, locks, and platform data. It uses ASoC control APIs, sysfs device attributes, MMIO helpers, and optional platform `force_ick_on` callbacks.

## Integration Points
The main McBSP driver calls sidetone start/stop around stream start/stop. RX-51 uses `omap_mcbsp_st_add_controls()` to add McBSP2 controls to its card. Sysfs `st_taps` configures filter coefficients outside ALSA controls.

## Risks
`st_taps_store()` parses comma-separated integers into a fixed 128-entry array without an explicit `i < 128` loop condition, so oversized input risks writing past the tap array. FIR load waits with a polling limit and only logs on timeout. Controls only support ports 2 and 3.

## Test/Build Signals
Build signals include the exported symbol for machine drivers. Runtime signals include creation of `st_taps`, available controls named `McBSP2 Sidetone...` or `McBSP3 Sidetone...`, warnings when no sidetone data exists, and hardware start/stop following stream activity.
