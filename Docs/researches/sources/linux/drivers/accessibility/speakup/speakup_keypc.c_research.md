# Research: sources/linux/drivers/accessibility/speakup/speakup_keypc.c

## Purpose
- Implements Speakup support for the internal Keynote Gold PC synthesizer using direct port probing and tight polling loops tuned to the device's writable/full semantics.
- It provides only a small variable set but owns its own probe, immediate output, catch-up, and flush logic.

## Important APIs/Data Structures
- Important routines are `synth_probe()`, `synth_immediate()`, `do_catch_up()`, `synth_flush()`, `keynote_release()`, and the debug helper `oops()`.
- Important state includes `synth_port`, the optional forced port parameter, the tiny `vars[]` table for caps/rate/pitch/direct, and the `synth_keypc` descriptor.

## Control Flow
- Probe honors an optional forced port or scans the known port list for a `0x80` signature, reserves the I/O range, and marks the synth alive if the signature matches.
- The catch-up loop polls the hardware until writable, sleeps when the synth reports full, drains one buffered character at a time, injects `PROCSPEECH` on word-boundary timeouts, and bails out through `oops()` if the hardware never transitions as expected.

## Dependencies
- Depends on direct I/O-port access, core Speakup buffering/timing variables, and the legacy serial-style transport conventions declared elsewhere in the subsystem.
- It also assumes the Keynote hardware uses the exact signature and status bits encoded in the probe and writable/full helpers.

## Integration Points
- Like the other internal-port synth drivers, this file plugs into the generic synth-registration and sysfs-var layers while bypassing the shared tty catch-up implementation.
- It still relies on the broader Speakup core for buffering, timing variables, and synth selection.

## Risks
- The driver is timing-sensitive and debug-light: if the port never flips writable, the only visibility is the `oops()` register dump and stalled speech.
- Because the probe accepts a single-byte signature, false positives or firmware quirks are harder to disambiguate than with richer interrogation-based drivers.

## Test/Build Signals
- Runtime success is a probe log naming the selected I/O range plus working speech without repeated `synth timeout` warnings.
- Build confidence comes from the file still matching core Speakup interfaces and low-level I/O helpers; real validation still depends on hardware behavior.
