# Research: sources/linux/include/drm/intel/intel_lpe_audio.h

## Purpose
Defines platform data passed from Intel display code to the HDMI LPE audio platform device for low-power audio on selected Intel systems.

## Important APIs/Data Structures
`HDMI_MAX_ELD_BYTES` is 128. `struct intel_hdmi_lpe_audio_port_pdata` stores ELD bytes, port, pipe, link-symbol clock, and DP/HDMI output type. `struct intel_hdmi_lpe_audio_pdata` stores up to three ports, counts, a notification callback, and a spinlock.

## Control Flow
Display code fills per-port ELD and topology data, registers or updates the LPE audio platform device, then calls `notify_audio_lpe` when a port changes.

## Dependencies
Depends on Linux integer and spinlock types and forward-declares `struct platform_device`.

## Integration Points
Integrates Intel display connector state with the LPE audio driver. The port array is explicitly for ports B, C, and D.

## Risks
Port numbering is compacted to 0 for B, 1 for C, and 2 for D, so mismatches can notify the wrong audio endpoint. ELD updates need spinlock protection.

## Test/Build Signals
Build signals are structure visibility to display and platform-audio code. Runtime signals include correct ELD propagation and audio notifications when display connectors change.
