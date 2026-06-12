# Research: sources/linux/drivers/accessibility/speakup/devsynth.c

## Purpose
This file exposes Speakup's generic synthesizer character streams to userspace through `/dev/synth` and `/dev/synthu`. It is the bridge for direct byte-oriented synth output and UTF-8-aware wide-character injection.

## Important APIs/Data Structures
- Static state:
  - `synth_registered`, `synthu_registered`
  - `dev_opened` single-open gate
- File operations:
  - `speakup_file_write()` for Latin-1/raw byte writes
  - `speakup_file_writeu()` for UTF-8 input converted to `u16`
  - `speakup_file_open()`, `speakup_file_release()`, `speakup_file_read()`
- Registration helpers:
  - `speakup_register_devsynth()`
  - `speakup_unregister_devsynth()`
- `miscdevice` descriptors `synth_device` and `synthu_device`.

## Control Flow
- Initialization code calls `speakup_register_devsynth()`, which registers `/dev/synth` and `/dev/synthu` as misc devices and logs success/failure.
- `open()` rejects access if no synth is present and enforces exclusive access with `xchg(&dev_opened, 1)`.
- `/dev/synth` writes copy user bytes in chunks, take `speakup_info.spinlock`, and pass data directly to `synth_write()`.
- `/dev/synthu` writes copy UTF-8 input, decode it incrementally with `synth_utf8_get()`, feed accepted `u16` values into `synth_buffer_add()`, and call `synth_start()` under the Speakup spinlock.
- Unload/shutdown calls `speakup_unregister_devsynth()`, deregistering whichever misc devices were successfully created.

## Dependencies
- Kernel miscdevice framework (`misc_register`, `misc_deregister`, `MISC_DYNAMIC_MINOR`).
- Userspace copy helpers and errno handling.
- Core Speakup symbols: `synth`, `synth_write`, `synth_utf8_get`, `synth_buffer_add`, `synth_start`, and `speakup_info.spinlock`.
- Assumes a valid active synthesizer object exists before device use.

## Integration Points
- Provides the user/kernel boundary for software synthesizers and testing workflows that want to inject data into Speakup without specific hardware backends.
- The UTF-8 path integrates directly with the ring buffer in `buffers.c`, while the raw byte path writes straight through to the synth backend.
- The single-open policy suggests consumers are expected to coordinate through one daemon or one direct user at a time.

## Risks
- `read()` is stubbed to always return `0`, so the device is effectively write-only despite looking like a normal character device.
- The exclusive-open flag is a plain integer reset in `release()` without extra locking; the intended usage is simple, but the policy is intentionally coarse.
- UTF-8 decoding keeps partial/incomplete sequences by shortening the consumed byte count, so callers must tolerate short writes.
- Device availability is tied to `synth` being non-NULL; userspace sees `-ENODEV` rather than a deferred-activation model.

## Test/Build Signals
- Registration logs explicitly name `/dev/synth` and `/dev/synthu`, making dmesg a direct runtime signal.
- The file is part of `speakup-y`, so every core Speakup build includes this interface.
- Successful builds require both miscdevice infrastructure and the core Speakup headers/functions referenced here.
