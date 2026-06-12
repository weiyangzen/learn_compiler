# Research: sources/linux/drivers/char/dtlk.c

## Purpose
Implements a polling-only character driver for the RC Systems DoubleTalk PC speech synthesizer. It maps TTS writes, optional LPC index reads, and interrogation/status ioctls onto ISA I/O ports.

## Important APIs/data structures
- Global port/device state: `dtlk_port_lpc`, `dtlk_port_tts`, `dtlk_has_indexing`, `dtlk_busy`.
- Wait/timer primitives: `dtlk_process_list`, `dtlk_timer`.
- File ops: `dtlk_read()`, `dtlk_write()`, `dtlk_poll()`, `dtlk_ioctl()`, `dtlk_open()`, `dtlk_release()`.
- Probing/status helpers: `dtlk_dev_probe()`, `dtlk_interrogate()`, `dtlk_readable()`, `dtlk_writeable()`, `dtlk_read_tts()`, `dtlk_read_lpc()`, `dtlk_write_tts()`.
- User ABI from `<linux/dtlk.h>`.

## Control flow
- `dtlk_init()` registers a dynamic major and calls `dtlk_dev_probe()` to scan a fixed port list, validate signatures, interrogate firmware, and determine whether index markers are supported.
- `write()` streams bytes to the TTS port, throttling with microsecond polling and occasional sleeps; nonblocking mode returns `-EAGAIN`, long stalls return `-EBUSY`.
- `read()` is only valid when indexing is available; it polls the LPC port for marker bytes and times out to `-EAGAIN`.
- `poll()` uses a timer to wake sleepers because the hardware provides no interrupts.
- `DTLK_INTERROGATE` ioctl serializes port interrogation and copies back a parsed `struct dtlk_settings`.

## Dependencies
- Legacy ISA I/O accessors `inb_p()`/`outb_p()`, `request_region()`, `release_region()`.
- Device constants and settings layout from `<linux/dtlk.h>`.
- Timer and waitqueue infrastructure for synthetic readiness notifications.

## Integration points
- Exposes a classic char device named `dtlk`.
- User space can send synthesizer commands over writes and retrieve device metadata through ioctls.
- Probe sequence sends initialization/index commands directly to the board firmware.

## Risks
- `dtlk_busy` is never set, so the intended exclusive-open guard is ineffective.
- All readiness detection is timing-sensitive polling on legacy I/O ports.
- Driver assumes fixed signatures and port ranges; unsupported board revisions may probe poorly.
- Cleanup writes farewell/clear commands unconditionally during module removal.

## Test/build signals
- Build signal: standalone module with no self-test hooks.
- Runtime signals: probe prints ROM version/serial and whether indexing is available; read/write helpers log timeouts.
- Practical validation is successful probe plus working `read`/`write`/`DTLK_INTERROGATE` behavior on hardware.
