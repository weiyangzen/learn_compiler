# Research: sources/linux/sound/firewire/motu/motu-protocol-v2.c

## Purpose
This file implements second-generation MOTU protocol handling for 828mk2, 896HD, Traveler, UltraLite, and 8pre devices. It covers clock control, model-dependent fetching-mode bits, stream packet format detection, and exported model specs.

## Important APIs/Data Structures
Exports include `snd_motu_protocol_v2_get_clock_rate()`, `set_clock_rate()`, `get_clock_source()`, `switch_fetching_mode()`, and `cache_packet_formats()`. Key registers are `V2_CLOCK_STATUS_OFFSET` and `V2_IN_OUT_CONF_OFFSET`. Model specs define protocol version, DSP/MIDI flags, and fixed PCM chunk counts.

## Control Flow
Rate operations map a register index to `snd_motu_clock_rates`. Clock-source parsing handles internal, ADAT, S/PDIF, SPH, word clock, and AES/EBU variants, with special cases for 896HD and optical/coax S/PDIF detection. Fetching-mode control skips models that require no action, otherwise toggles fetch and model-specific bits using Cyclone or Spartan helper logic. Packet-format caching initializes message chunks and byte offsets, copies fixed chunks, then adds ADAT channels when optical input/output interfaces are configured for ADAT.

## Dependencies
The file depends on MOTU transaction helpers, common clock tables, and `struct snd_motu_spec` flags from `motu.h`. It uses `memcpy()` to seed packet-format arrays from spec data.

## Integration Points
Protocol dispatchers in `motu.h` call these functions for v2 devices. The cached formats shape ALSA PCM channel/rate constraints and AMDTP parameter setup. Fetching mode is invoked during stream start/finish in `motu-stream.c`.

## Risks
The S/PDIF optical-source branch reads `V2_IN_OUT_CONF_OFFSET` but checks the original clock-status `data` against optical-interface masks; if those masks are not present in that register value, source classification can be wrong. Model-specific FPGA behavior is encoded as fixed conditionals and may not generalize to unlisted variants.

## Test/Build Signals
No in-file tests exist. Build coverage comes from compiling the MOTU module. Runtime signals include correct proc format channel counts when toggling ADAT optical modes and stable stream startup for Traveler/UltraLite/8pre fetching-mode behavior.
