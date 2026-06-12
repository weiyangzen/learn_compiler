# Research: sources/linux/drivers/accessibility/speakup/speakup_dtlk.c

## Purpose
- Implements Speakup support for the internal DoubleTalk PC synthesizer using direct port probing, status-bit polling, ROM interrogation, and synth-supplied indexing support.
- It is a custom hardware driver rather than a generic tty-backed wrapper.

## Important APIs/Data Structures
- Important routines are `synth_probe()`, `synth_immediate()`, `do_catch_up()`, `synth_flush()`, `synth_read_tts()`, `synth_interrogate()`, and `dtlk_release()`, all organized around the `synth_dtlk` descriptor.
- Key data structures are the `vars[]` command table, the `synth_settings` structure from `speakup_dtlk.h`, and the `indexing` descriptor that advertises `"\x01%di"` support to the core.

## Control Flow
- Probe reserves one of several candidate port ranges, waits for the board-ready signature, interrogates the device with `"\x18\x01?"`, parses the returned settings block, and logs ROM version plus serial number before marking the synth alive.
- The catch-up loop polls the board's writable/full bits, drains buffered speech one character at a time, inserts `PROCSPEECH` at word-boundary timeouts, and flushes by sending `SYNTH_CLEAR` and waiting for writability to settle.

## Dependencies
- Depends on the core Speakup buffer/variable helpers, on direct I/O-port access, and on the hardware protocol constants and `struct synth_settings` layout defined in `speakup_dtlk.h`.
- It uses `spk_serial_io_ops` in the descriptor for shared serial-style operations, but much of the actual device logic is local and status-bit specific.

## Integration Points
- The driver is one of the synth modules that expose indexing back to the core read-all logic, and its interrogation path consumes the shared settings structure defined in the header companion.
- Its per-synth sysfs attributes also rely on the exported `spk_var_show()`/`spk_var_store()` callbacks from `kobjects.c`.

## Risks
- Probe and steady-state output are both tied to magic port signatures and busy-wait loops, so hardware differences or timing regressions can break the driver without much graceful degradation.
- The interrogation parser assumes a very specific response layout, making it vulnerable to truncated or variant firmware responses.

## Test/Build Signals
- Runtime success includes a probe log with ROM version and serial number, usable speech output, and working index commands for read-all integration.
- Build confidence comes from the header/driver agreement on `struct synth_settings` and from the low-level port logic compiling cleanly against current kernel I/O helpers.
