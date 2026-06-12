# Research: sources/linux/sound/firewire/motu/motu-protocol-v3.c

## Purpose
This file implements third-generation MOTU protocol support for mk3 and related devices. It handles clock rate/source control, frame-fetching control, optical-interface-dependent packet format detection, and model spec definitions.

## Important APIs/Data Structures
Exports are the v3 protocol implementations declared in `motu.h`, plus specs for 828mk3, 896mk3, Traveler mk3, UltraLite mk3, Audio Express, Track16, and 4pre. Key registers are `V3_CLOCK_STATUS_OFFSET` and `V3_OPT_IFACE_MODE_OFFSET`. `V3_MSG_FLAG_CLK_CHANGED` is used with `motu->msg` and `motu->hwdep_wait` to wait after clock changes.

## Control Flow
Rate getters decode the clock-rate index from the status register. Rate setters update the register, clear frame fetching, and wait up to four seconds for an async notification when the value changes. Source getters decode internal, word, SPH, AES/EBU, coax S/PDIF, and optical interface A/B, using the optical-mode register to distinguish ADAT from S/PDIF. Packet-format caching copies fixed chunks and, for models with optical interfaces, adds S/PDIF or ADAT channel counts per enabled optical input/output.

## Dependencies
The file depends on MOTU transactions, wait queues, delay/jiffies helpers, common clock-rate tables, and async notification delivery from `motu-transaction.c`.

## Integration Points
`motu.h` dispatches v3 protocol operations here. `motu-stream.c` uses fetching mode and packet formats during duplex stream setup. `motu-pcm.c` uses rate/source behavior for ALSA constraints.

## Risks
Clock-rate changes depend on a notification arriving in `motu->msg`; missed or masked messages produce timeouts. `snd_motu_protocol_v3_switch_fetching_mode()` returns success when the initial register read fails, which can hide a device communication failure. Packet format logic is gated by a fixed list of models.

## Test/Build Signals
No local tests are present. Build validation is the MOTU module. Runtime checks should cover clock-rate changes with notification delivery, optical A/B mode changes, and stream start/stop across all v3 specs.
