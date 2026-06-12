# Research: sources/linux/sound/firewire/motu/motu-protocol-v1.c

## Purpose
This file implements first-generation MOTU protocol operations for the original 828 and 896 models: clock rate/source access, frame-fetching control, packet-format discovery, and model spec definitions.

## Important APIs/Data Structures
The exported functions are `snd_motu_protocol_v1_get_clock_rate()`, `set_clock_rate()`, `get_clock_source()`, `switch_fetching_mode()`, and `cache_packet_formats()`. The file defines register offsets and bit masks for the 828 status register at `0x0b00` and 896 status register at `0x0b14`, and exports `snd_motu_spec_828` and `snd_motu_spec_896`.

## Control Flow
Clock getters read a model-specific status register and parse bitfields into common MOTU rates or clock-source enums. Clock setters preserve unrelated status bits and update only the rate field. Fetching mode toggles stream/frame-fetch bits; the 828 path sleeps before enabling fetch/output to work around output muting. Packet-format caching starts from fixed PCM chunks in the spec and then adds optical ADAT channels according to model-specific assumptions or register flags.

## Dependencies
It depends on `snd_motu_transaction_read()` and `snd_motu_transaction_write()` for big-endian FireWire register transactions, `msleep()` for timing workarounds, and common clock tables/enums from `motu.h`.

## Integration Points
The inline protocol dispatchers in `motu.h` route v1 devices here. `motu-stream.c` uses the format cache and fetching-mode controls when reserving and starting streams. `motu-pcm.c` uses rate/source queries for ALSA constraints.

## Risks
The 896 spec lacks an explicit `.protocol_version`, relying on enum zero matching `SND_MOTU_PROTOCOL_V1`; this is correct but fragile to enum changes. Packet format detection is partly assumption-based for 896 because current optical configuration is not readable. Register bit mistakes can affect clocking and output enable state.

## Test/Build Signals
There are no local tests. Build validation is through the MOTU module. Runtime signals include correct proc `clock`/`format` output, successful 44.1/48 kHz operation on 828, successful 44.1-96 kHz operation on 896, and clean stream start/stop without muted output.
