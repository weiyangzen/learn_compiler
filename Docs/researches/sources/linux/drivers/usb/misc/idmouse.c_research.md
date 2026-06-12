# Research: sources/linux/drivers/usb/misc/idmouse.c

## Purpose
This file implements a USB character driver for Siemens ID Mouse and Cherry FingerTIP fingerprint sensors. It captures a grayscale fingerprint frame from the device and exposes it as a PGM image through `/dev/idmouse%d`.

## Important APIs/data structures
`struct usb_idmouse` tracks the USB device and interface, bulk-in buffer and endpoint, packet sizing, open/present flags, and mutex. `idmouse_create_image()` performs sensor command sequencing and bulk image acquisition. File operations include `open`, `read`, and `release`.

Device command constants include `FTIP_RESET`, `FTIP_ACQUIRE`, `FTIP_RELEASE`, `FTIP_BLINK`, and `FTIP_SCROLL`, sent through the `ftip_command()` vendor control-message macro.

## Control flow
Probe accepts only the data interface class `0x0a`, finds a bulk-in endpoint, allocates a buffer large enough for a PGM header plus image data, registers a USB class device, and enables autosuspend support. Opening the device is exclusive. On open, the driver wakes the interface, calls `idmouse_create_image()`, then stores the ready image in memory for later reads.

`idmouse_create_image()` writes the PGM header, sends release/blink/acquire/reset command sequences, repeatedly performs blocking bulk reads until the image size is filled, validates expected black and white borders, then releases the sensor. `read()` serves the stored image with `simple_read_from_buffer()`. Disconnect deregisters the minor and frees immediately or defers until release if open.

## Dependencies
The file depends on USB core, USB class-device registration, runtime PM, completions/signal checks, mutexes, uaccess helpers, and blocking bulk transfers. It binds to Siemens vendor `0x0681` products `0x0005` and `0x0010`.

## Integration points
Userspace reads fingerprint images from `/dev/idmouse%d` in PGM format. USB core handles probe, disconnect, suspend, and resume. Runtime PM brackets image capture only, because no ongoing I/O is expected after open succeeds.

## Risks
Image capture happens in `open()`, so opening can block for bulk reads and fail with retry-oriented `-EAGAIN` after border validation or packet-size fallback. The driver increases bulk packet read size to `0x200` for speed and falls back only after a read error. It supports a single opener, and disconnect lifetime depends on the open flag. The border checks are device-format assumptions and may reject noisy but otherwise useful frames.

## Test/build signals
Build signals include `module_usb_driver()`, the USB ID table, and the class driver. Runtime signals include `/dev/idmouse*` creation, exclusive open behavior, successful control command sequence, full `IMGSIZE` PGM reads, retry on invalid border frames, autosuspend interaction, and safe unplug during open file lifetime.
