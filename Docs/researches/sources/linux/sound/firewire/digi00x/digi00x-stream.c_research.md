# Research: sources/linux/sound/firewire/digi00x/digi00x-stream.c

## Purpose

Manages Digi00x duplex isochronous streaming, including device register programming, local/external clock queries, AMDTP stream initialization, resource reservation, start/stop, bus-reset updates, and user-space stream locking notifications.

## Important APIs and Data Structures

Exports the rate/channel tables and functions such as `snd_dg00x_stream_get_local_rate()`, `snd_dg00x_stream_set_local_rate()`, `snd_dg00x_stream_get_clock()`, `snd_dg00x_stream_reserve_duplex()`, `snd_dg00x_stream_start_duplex()`, and lock helpers. Important state lives in `struct snd_dg00x`, two `amdtp_stream`s, two `fw_iso_resources`, and one `amdtp_domain`.

## Control Flow

Reservation reads the current rate, stops any old domain, finishes the device session, frees channels, programs the new rate, allocates rx/tx resources, and sets domain period events. Starting updates resources after bus resets, writes device channel/session registers, adds rx and tx streams to the domain, starts the domain, and waits up to 200 ms for readiness.

## Dependencies

Depends on `snd_fw_transaction()` for device register IO, `fw_iso_resources_*` for channel/bandwidth allocation, `amdtp_dot_*` for Digi00x packet formatting, and AMDTP domain APIs for synchronized duplex operation.

## Integration Points

Used by Digi00x PCM, MIDI, hwdep, bus update, and card free paths. The device-specific session registers bridge Linux isochronous channels to the Digi00x firmware.

## Risks

Device start order is fragile: comments note that the device will not transmit until it receives packets. Resource update failures after bus reset must stop the domain. Error paths must free both channels consistently and avoid leaving streaming registers active.

## Test and Build Signals

Signals include successful init/destroy during probe/remove, clean rate changes, duplex readiness before timeout, resource reallocation after bus reset, and lock events visible through hwdep.
