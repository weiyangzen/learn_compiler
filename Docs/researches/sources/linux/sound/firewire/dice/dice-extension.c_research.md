# Research: sources/linux/sound/firewire/dice/dice-extension.c

## Purpose
This file detects stream formats using the TCAT DICE extension application protocol available on some TCD2210/TCD2220 devices.

## Important APIs/Data Structures
It defines extension-space offsets under `DICE_EXT_APP_SPACE`, stream entry layout constants, and helpers for reading stream entries into `tx_pcm_chs`, `rx_pcm_chs`, `tx_midi_ports`, and `rx_midi_ports`.

## Control Flow
`snd_dice_detect_extension_formats()` reads extension section pointers, rejects duplicated section offsets as unsupported, locates the application section, and calls `detect_stream_formats()`. Detection iterates low/middle/high modes, skips unsupported clock-capability groups, reads TX/RX stream counts, and records per-stream audio/MIDI counts.

## Dependencies
The file depends on raw FireWire transactions, DICE clock capability bits, and shared DICE stream arrays.

## Integration Points
Generic current-format detection tries this first, and several explicit device IDs use it directly. The populated format cache drives PCM device creation and stream reservation.

## Risks
Devices with malformed or duplicated extension pointers fall back with `-ENXIO`. Section offsets and entry sizes are protocol-specific; stale constants would misread format data.

## Test/Build Signals
Runtime signals include successful format detection across all supported rate modes and absence of fallback to current-only detection for extension-capable devices.
