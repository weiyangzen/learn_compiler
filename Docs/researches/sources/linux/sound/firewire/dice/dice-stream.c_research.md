# Research: sources/linux/sound/firewire/dice/dice-stream.c

## Purpose
This file implements DICE stream format modes, clock selection, ISO resource allocation, stream register programming, AMDTP domain start/stop, bus-reset handling, and stream lock notifications.

## Important APIs/Data Structures
`snd_dice_rates` lists seven supported rates grouped into low/middle/high modes. `struct reg_params` stores TX/RX stream count and register block size. Per-stream `fw_iso_resources` and `amdtp_stream` arrays support up to `MAX_STREAMS`.

## Control Flow
Reservation reads current rate, stops existing sessions when needed, selects the target clock, re-reads stream counts, configures AM824 parameters, allocates ISO resources, and stores domain period sizes. Startup writes ISO channels and speeds into TX/RX registers, sets `GLOBAL_ENABLE`, starts the AMDTP domain, and waits for readiness. Stop clears stream registers, clears enable, stops the domain, and frees resources.

## Dependencies
The file depends on DICE transactions, DICE interface constants, FireWire ISO resources, AM824 AMDTP helpers, and common AMDTP domain APIs.

## Integration Points
PCM and MIDI callbacks use the lifecycle functions. Transaction bus-reset reinit calls `snd_dice_stream_update_duplex()` to force orderly restart.

## Risks
High rates may use dual-wire layout unless disabled for compliant models. Cached format mismatch against current hardware registers is treated as protocol error. DICE firmware disables streaming after bus reset, so applications must recover.

## Test/Build Signals
Runtime signals include successful clock acceptance, ISO resource allocation per active stream, correct TX/RX register programming, `GLOBAL_ENABLE` success, and readiness within 200 ms.
