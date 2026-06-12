# Research: sources/linux/sound/x86/intel_hdmi_audio.c

## Purpose
This file implements the Intel HDMI/DP LPE ALSA platform driver used on Atom-class systems where i915 exposes a low-power HDMI audio block instead of standard HDAudio.

## Important APIs/Data Structures
The file defines PCM callbacks in `had_pcm_ops`, IEC958/ELD controls in `had_controls`, platform probe via `hdmi_lpe_audio_probe`, interrupt handling through `display_pipe_interrupt_handler`, and i915 notification handling through `notify_audio_lpe` and `had_audio_wq`. It operates on `struct snd_intelhad` and `struct snd_intelhad_card` from `intel_hdmi_audio.h`, plus register unions and constants from `intel_hdmi_lpe_audio.h`.

## Control Flow
Probe validates i915 platform data, maps MMIO, requests the display-pipe IRQ, creates an ALSA card, creates one playback PCM per port, installs controls/channel maps/jacks, registers the card, publishes the notification callback to i915 data, enables runtime PM, and schedules work for pending port state. Hotplug work copies ELD and clock/link data from i915 port data, updates connection state, rebuilds channel maps, reports jack state, and restarts clock programming if a stream is active. ALSA prepare programs N/CTS or DP Maud values, infoframes, channel status, audio config, ring buffer descriptors, and channel swapping. Trigger enables/disables audio. The IRQ handler acknowledges per-pipe underrun/buffer-done bits, advances buffer descriptors, reports periods, or stops streams on xrun.

## Dependencies
It depends on Linux platform devices, MMIO, IRQs, runtime PM, DMA masks, ALSA core/PCM/control/jack APIs, DRM ELD helpers, and `drm/intel/intel_lpe_audio.h` platform data supplied by i915.

## Integration Points
i915 creates the `hdmi-lpe-audio` platform device and receives `notify_audio_lpe`. ALSA exposes PCM, IEC958, ELD, channel-map, and jack interfaces. Hardware integration is through HDMI audio registers under the mapped display MMIO resource.

## Risks
The driver is concurrency-sensitive: IRQs, hotplug work, runtime PM, and ALSA callbacks all touch stream state. Register programming includes hardware workarounds such as cached `AUD_CONFIG`. Hot-unplug while a stream is active deliberately forces xrun. The code assumes limited pipes/ports and 32-bit DMA addressing.

## Test/Build Signals
Build requires `CONFIG_HDMI_LPE_AUDIO` with i915 DRM and ALSA PCM. Runtime signals include platform probe, ALSA card registration, jack events on display hotplug, valid ELD reads, successful playback at supported rates/formats, buffer-done IRQs, and clean suspend/resume.
