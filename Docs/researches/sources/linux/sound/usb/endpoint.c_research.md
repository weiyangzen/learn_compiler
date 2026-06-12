# Research: sources/linux/sound/usb/endpoint.c

## Purpose
`endpoint.c` implements the USB-audio endpoint runtime: endpoint creation, open/close refcounting, interface and clock coordination, URB allocation, packet sizing, start/stop, sync feedback handling, and completion callbacks.

## Important APIs/data structures
Public APIs include `snd_usb_add_endpoint()`, `snd_usb_get_endpoint()`, `snd_usb_endpoint_open()`, `snd_usb_endpoint_close()`, `snd_usb_endpoint_set_params()`, `snd_usb_endpoint_prepare()`, `snd_usb_endpoint_start()`, `snd_usb_endpoint_stop()`, `snd_usb_endpoint_release()`, `snd_usb_endpoint_free_all()`, `snd_usb_endpoint_set_sync()`, `snd_usb_endpoint_set_callback()`, and packet helpers. Internal `snd_usb_iface_ref` and `snd_usb_clock_ref` track shared interface altsetting and clock-rate state.

## Control flow
PCM hw_params opens an endpoint and records current format/rate/period settings. `snd_usb_endpoint_set_params()` releases old URBs, computes nominal packet sizes, allocates data or sync URBs, and updates shared clock refs. `snd_usb_endpoint_prepare()` resets/sets interface altsettings, applies quirks, initializes pitch/rate, and marks the endpoint prepared. Start submits URBs or queues ready playback URBs for implicit feedback. Completion retires data, parses sync packets, prepares the next URB, resubmits, or reports XRUNs.

## Dependencies
It depends on `card.h`, `helper.h`, `pcm.h`, `clock.h`, USB core URB APIs, ALSA PCM runtime state, and quirk hooks.

## Integration points
PCM code supplies prepare/retire callbacks for audio data. `implicit.c` sets sync endpoint metadata consumed here. `clock.c` handles rate setup. Sync endpoints feed adaptive playback through `snd_usb_handle_sync_urb()`.

## Risks
Concurrency is high: atomic endpoint states, spinlocks, completion callbacks, and mutex-protected setup interact. Risks include URB leaks, queue overflows in implicit feedback, mismatched shared clock rates, stale callbacks after stop, and endpoint/interface refcount imbalance.

## Test/build signals
Signals include URB allocation/submission errors, "Incompatible EP setup", clock-rate mismatch logs, `usb_set_interface` failures, timeout clearing URBs, and ALSA XRUNs. Build validates URB, PCM, and quirk API compatibility.
