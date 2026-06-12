# Research: sources/linux/drivers/accessibility/speakup/speakup_apollo.c

## Purpose
- Implements Speakup support for the Apollo II synthesizer, including its command set, voice/language parameters, and a custom catch-up loop that pulses RTS when the synth refuses output.
- It is a tty-transport synth module with device-specific pacing behavior rather than a pure thin wrapper around the generic catch-up logic.

## Important APIs/Data Structures
- The main objects are `synth_apollo`, `vars[]`, `synth_attrs[]`, and the custom `do_catch_up()` routine.
- The driver exposes Apollo-specific `lang`, `voice`, `rate`, `pitch`, and `vol` variables while reusing `spk_ttyio_ops`, `spk_ttyio_synth_probe()`, `spk_ttyio_synth_immediate()`, and `spk_ttyio_release()` for transport.

## Control Flow
- Probe is generic tty probe only; the distinctive logic lives in `do_catch_up()`, which peeks at the next buffered character, tries to write it, toggles `UART_MCR_RTS` if the write path reports backpressure, and inserts `PROCSPEECH` pauses when the configured jiffy window expires on whitespace.
- Flush requests are serviced via `spk_synth_flush()`, while the catch-up loop continually re-reads `DELAY`, `FULL`, and `JIFFY` variables under the Speakup spinlock to stay aligned with runtime tuning.

## Dependencies
- Depends on the tty transport backend, the core speech buffer and variable helpers, and UART modem-control constants for the RTS pulse workaround.
- It also assumes the Apollo device responds positively to the chosen command vocabulary and to the explicit RTS manipulation used during congestion.

## Integration Points
- This module is one of the synthesizers that reuse the generic tty transport but still replace the shared catch-up logic to implement device-specific flow-control behavior.
- Its sysfs group and `spk_synth` descriptor plug into the same synth-selection and variable-management paths as every other Speakup driver.

## Risks
- The manual RTS toggle path is the main special-case risk: it encodes device-specific recovery behavior that may not generalize well across adapters or USB serial implementations.
- Because the driver does not interrogate the device, misconfiguration may only surface later as stalled or oddly paced output rather than a clear probe failure.

## Test/Build Signals
- Useful runtime signals are that Apollo speech starts after the generic tty probe and remains responsive even when the device applies backpressure.
- Build signals are that the module still matches the tty backend and modem-control APIs and that its variable declarations map cleanly into the shared sysfs layer.
