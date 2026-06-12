# Research: sources/linux/drivers/accessibility/speakup/speakup_audptr.c

## Purpose
- Implements Speakup support for the Audapter synthesizer, including its command strings, punctuation/rate controls, custom flush sequence, and a version-query probe helper.
- The file is mostly a tty-backed synth descriptor plus a small amount of device-specific control logic.

## Important APIs/Data Structures
- Important routines are `synth_probe()`, `synth_flush()`, and `synth_version()`, alongside the `synth_audptr` descriptor and its `vars[]` table.
- The driver delegates transport to `spk_ttyio_ops` and generic catch-up to `spk_do_catch_up()`, but overrides flushing to send `SYNTH_CLEAR` via `send_xchar()` followed by `PROCSPEECH`.

## Control Flow
- Probe runs the generic tty probe and, on success, sends `"\x05[Q]"` to read back a device version string that begins with `A` and continues until newline.
- Normal buffered speech uses the shared catch-up helper, while flushes clear the tty buffer, send the synth clear byte, and then send a process-speech byte to restart output coherently.

## Dependencies
- Depends on the tty transport backend, core variable/sysfs helpers, and the synth's simple query/flush protocol.
- The version path also assumes blocking byte reads through `synth_in()` are safe and that the device really emits the expected `A...\n` banner.

## Integration Points
- This driver is a relatively thin specialization layer over the common tty transport, contributing only Audapter-specific variable encodings and a probe-time identification step.
- It plugs into the same synth-selection and sysfs machinery as the rest of the Speakup synth modules.

## Risks
- A notable local risk is that `synth_probe()` returns `0` unconditionally even though it stores `failed` in `synth->alive`; callers therefore rely on the side effect more than the return value, which is easy to misread or break later.
- The blocking version-read loop can also misbehave if the device never sends the expected prefix or terminator.

## Test/Build Signals
- Runtime success is indicated by the version log emitted by `synth_version()` and working Audapter speech after tty setup.
- Build confidence comes from the module still matching the generic tty transport contracts and exposing a valid sysfs attribute set.
