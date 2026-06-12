# Research: sources/linux/sound/soc/sof/intel/hda.h

## Purpose
This header is the shared contract for Intel SOF HDaudio support. It defines HDA/DSP register offsets, bit masks, timeout constants, mailbox and SRAM layout, stream limits, firmware status/error codes, platform private structures, callback prototypes, and compile-time stubs for optional HDA codec, SoundWire, and probes support.

## Important APIs and Data Structures
- Register and bit definitions cover PCI power/clock control, HDA global interrupt/status, PP/SPIB/DRSM capabilities, stream descriptor fields, DSP IPC registers, D0i3, core power/reset/stall masks, CNL/MTL IPC, SRAM windows, and ROM status/error encodings.
- `struct sof_intel_hda_dev` stores HDA platform state including descriptor pointer, stream count, NHLT/SoundWire context, DMA buffers, D0i3 work, IMR boot flags, and mic privacy state.
- `struct sof_intel_hda_stream` wraps `hdac_ext_stream` with SOF device pointer, completion, flags, and reservation state.
- `struct sof_intel_dsp_desc` describes per-platform cores, IPC registers, SoundWire bases/callbacks, boot/power callbacks, quirks, IP version, and platform name.
- Function prototypes expose HDA probe/remove, stream, PCM, IPC, trace, SoundWire, codec, machine-select, and DAI DMA helpers.

## Control Flow
The header does not execute logic, but it shapes control flow by selecting real functions or inline stubs based on Kconfig. Platform implementations fill `sof_intel_dsp_desc` and `snd_sof_dsp_ops`, while generic HDA code calls through descriptor callbacks for SoundWire IRQ checks, IPC checks, firmware boot, core power, and interrupt disable. Stream and PCM code share common prototypes and register macros from this header.

## Dependencies
It depends on SOF core structures, ALSA/ASoC structures, HDaudio extension types, SoundWire declarations under optional configs, and kernel bit macros. Consumers must include it consistently to share register definitions and avoid duplicated platform-specific constants.

## Integration Points
Every assigned C file includes this header directly or indirectly. PCI platform files reference chip descriptors declared here. `hda.c` consumes the lifecycle and machine-selection declarations. `hda-stream.c`, `hda-pcm.c`, `hda-trace.c`, and `hda-sdw-bpt.c` use stream and register definitions. Optional HDA codec and SoundWire code rely on inline no-op stubs when the feature is disabled.

## Risks
Because this file centralizes register programming constants, incorrect masks or offsets can break boot, IPC, stream DMA, or power management across many platforms. Stub behavior must match real-function semantics closely enough for configs without HDA codec/SoundWire/probes. Platform descriptor fields are broad and partially optional; missing callbacks can silently disable features such as SoundWire IRQs or mic privacy. Any change to structure layout or exported prototypes can create cross-file build failures.

## Test and Build Signals
Build signals include all assigned platform variants compiling with different Kconfig combinations. Runtime validation comes indirectly through successful firmware boot, IPC exchange, stream DMA, SoundWire enumeration, codec probing, D0i3 transitions, and debug dumps that decode firmware state/error fields defined here.
