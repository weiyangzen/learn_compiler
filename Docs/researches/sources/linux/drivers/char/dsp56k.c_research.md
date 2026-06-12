# Research: sources/linux/drivers/char/dsp56k.c

## Purpose
Provides a character driver for the Atari DSP56001 host interface. It supports bootstrapping DSP code, variable-width read/write transfers, and a small ioctl surface for host flags and commands.

## Important APIs/data structures
- Global device state: `struct dsp56k_device { in_use, maxio, timeout, tx_wsize, rx_wsize; }`.
- Low-level host interface macros around `dsp56k_host_interface`.
- Transfer helpers encoded as macros: `handshake`, `tx_wait`, `rx_wait`.
- Firmware bootstrap path: `dsp56k_upload()`, `request_firmware("dsp56k/bootstrap.bin")`.
- File ops: `dsp56k_read()`, `dsp56k_write()`, `dsp56k_ioctl()`, `dsp56k_open()`, `dsp56k_release()`.

## Control flow
- `dsp56k_init_driver()` verifies Atari DSP presence, registers the fixed major char device, creates a `dsp56k` class/device node, and exposes one minor.
- `open()` enforces single-user access with `test_and_set_bit()`, resets transfer parameters, disables host interrupts, and clears host flags.
- `read()` and `write()` select behavior by configured word size 1/2/3/4 bytes and use the handshake macro to poll DSP TX/RX readiness with sleeps.
- `DSP56K_UPLOAD` ioctl serializes through `dsp56k_mutex`, resets the DSP, loads bootstrap firmware, transfers the user binary, then writes the magic execute word.
- Additional ioctls change RX/TX width, manipulate host flag outputs, or issue host commands.

## Dependencies
- Atari-specific hardware symbols from `<asm/atarihw.h>`, `<asm/dsp56k.h>`, and the global `dsp56k_host_interface`.
- Firmware loader, char-device core, and uaccess helpers.
- Boot firmware asset `dsp56k/bootstrap.bin`.

## Integration points
- User space talks through `/dev/dsp56k` on `DSP56K_MAJOR`.
- The driver depends on the firmware subsystem for the bootstrap image.
- Host flag and command ioctls are the main coordination point with DSP-side firmware.

## Risks
- Driver assumes old Atari host-interface semantics and uses polling sleeps instead of interrupts.
- `get_user()` calls inside tight transfer loops ignore their return values in the macro bodies.
- Only one minor is implemented; unknown minors error out noisily.
- Bootstrap path registers a temporary platform device only to satisfy firmware loading.

## Test/build signals
- Build signal: module advertises `MODULE_FIRMWARE("dsp56k/bootstrap.bin")`.
- Runtime signals: logs hardware absence, registration failures, or firmware load errors.
- No in-file tests; practical validation is successful open, upload, and bidirectional DSP transfers.
