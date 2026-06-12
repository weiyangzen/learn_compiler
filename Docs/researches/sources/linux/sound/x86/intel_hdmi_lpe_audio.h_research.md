# Research: sources/linux/sound/x86/intel_hdmi_lpe_audio.h

## Purpose
This header captures the HDMI/DP LPE audio hardware contract: PCM limits, sample/link clock constants, register offsets, register bitfield unions, and status/control bit masks.

## Important APIs/Data Structures
Important constants include channel/rate limits, ring-buffer count, DMA buffer size/alignment limits, DP link rates, precomputed DP Maud values, HDMI N/CTS support values, infoframe words, and underrun/buffer-done status bits. Register offsets are defined in `enum hdmi_ctrl_reg_offset_common` and `enum hdmi_ctrl_reg_offset`. Bitfield unions model `AUD_CONFIG`, channel status registers, CTS/N registers, buffer config/address/length, control state, and infoframe payload words.

## Control Flow
There is no execution path, but `intel_hdmi_audio.c` writes these registers during prepare, trigger, IRQ acknowledgement, hotplug transitions, and ring-buffer advancement.

## Dependencies
The file is self-contained apart from common integer types provided by included kernel context. It is included by `intel_hdmi_audio.h`.

## Integration Points
The constants map directly to the LPE audio MMIO block that i915 exposes through the platform device resource. ALSA runtime parameters are translated into these register fields by the driver C file.

## Risks
Incorrect bitfield layouts or offsets would program hardware incorrectly. Several values encode HDMI/DP specification requirements, so changing them affects audio clock recovery, channel layout, and interrupt behavior.

## Test/Build Signals
Build validation is structural. Runtime validation requires HDMI/DP playback across stereo and multichannel layouts, several sample rates, underrun recovery, and buffer-done interrupts.
