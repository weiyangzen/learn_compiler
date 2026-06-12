# Research: sources/linux/drivers/accessibility/speakup/speakup_dummy.c

## Purpose
- Implements a dummy Speakup synthesizer that targets a tty-backed text consumer and is mainly useful for testing or for a simple software/text console sink.
- It supplies a human-readable command vocabulary and uses Unicode-capable generic catch-up rather than any device-specific transport logic.

## Important APIs/Data Structures
- The main objects are `synth_dummy`, the `vars[]` table including `PAUSE`, `RATE`, `PITCH`, `INFLECTION`, `VOL`, `TONE`, and `PUNCT`, plus the simple `read_buff_add()` logger.
- Runtime behavior is delegated to `spk_ttyio_synth_probe()`, `spk_ttyio_release()`, `spk_ttyio_synth_immediate()`, `spk_do_catch_up_unicode()`, and `spk_synth_flush()`.

## Control Flow
- There is no custom probe or catch-up logic: module registration makes the dummy synth available, tty transport opens the configured endpoint, and the generic Unicode catch-up path drains the core speech buffer into the tty output path.
- Any inbound bytes are only logged by `read_buff_add()`, which makes the receive side more diagnostic than functional.

## Dependencies
- Depends on the tty transport backend, the generic Unicode buffer-drain helper, and the core var/sysfs layer.
- The intended sink must understand the simple text protocol encoded by the format strings in `vars[]` and `init`.

## Integration Points
- This driver is a useful low-complexity endpoint for exercising the core Speakup pipeline without requiring real speech hardware, since it reuses the same variable and buffer management as the other drivers.
- Its Unicode catch-up path also makes it a consumer of the subsystem's wide-character output support rather than the legacy Latin-1-only path used by several older synths.

## Risks
- Because it is so thin, most problems will come from the chosen tty endpoint or from unrealistic expectations about what the dummy backend should do with inbound data.
- Its receive callback logs every character with `pr_info()`, which is useful for debugging but potentially noisy if the endpoint is chatty.

## Test/Build Signals
- Runtime success is that selecting `dummy` yields visible text-oriented output on the configured tty and that Unicode characters are not dropped by the catch-up path.
- Build signals are minimal: it mainly needs to stay aligned with the tty transport and core Unicode helpers.
