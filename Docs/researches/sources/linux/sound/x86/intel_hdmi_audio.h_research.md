# Research: sources/linux/sound/x86/intel_hdmi_audio.h

## Purpose
This header defines the private state structures and channel-allocation helper types for the Intel HDMI/DP LPE audio driver.

## Important APIs/Data Structures
Constants include `MAX_PB_STREAMS`, `MAX_CAP_STREAMS`, `BYTES_PER_WORD`, and `INTEL_HAD`. `enum cea_speaker_placement` models CEA speaker bits. `struct cea_channel_speaker_allocation` and `struct channel_map_table` support ELD-to-ALSA channel map conversion. `struct pcm_stream_info` tracks the active ALSA substream and a refcount. `struct snd_intelhad` holds per-port state: ELD, connection state, register cache, locks, runtime stream/ring positions, clock/link state, channel map, work item, and jack. `struct snd_intelhad_card` holds the ALSA card, MMIO base, IRQ, pipe/port counts, and up to three port contexts.

## Control Flow
The header has no direct execution, but its state is initialized by probe, updated by hotplug work, consumed by PCM callbacks, and accessed by IRQ handlers.

## Dependencies
It includes `intel_hdmi_lpe_audio.h` for hardware register constants and unions, and relies on ALSA and kernel types included by the C file.

## Integration Points
`intel_hdmi_audio.c` uses these structures as its core private data. i915 platform data fills the dynamic ELD/pipe/clock fields indirectly through the workqueue path.

## Risks
The active substream refcount is manually managed under `had_spinlock`; imbalance can block close or allow IRQ use-after-close. Fixed `pcm_ctx[3]` assumes the platform exposes no more than three relevant ports.

## Test/Build Signals
Compilation validates the register and state-field contract with `intel_hdmi_audio.c`. Runtime signals are stable channel maps, jack reporting, and correct stream pointer updates across hotplug and IRQ paths.
