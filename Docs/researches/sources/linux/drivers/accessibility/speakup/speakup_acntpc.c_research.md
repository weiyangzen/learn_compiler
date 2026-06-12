# Research: sources/linux/drivers/accessibility/speakup/speakup_acntpc.c

## Purpose
- Implements Speakup support for the internal Accent PC synthesizer using direct port probing and a custom catch-up loop tuned to the device's writable/full semantics.
- It wraps the hardware-specific behavior in a `spk_synth` descriptor and exposes per-synth sysfs tunables for caps strings, rate, pitch, volume, tone, and timing parameters.

## Important APIs/Data Structures
- Important routines are `synth_probe()`, `synth_immediate()`, `do_catch_up()`, `synth_flush()`, and `accent_release()`, with the module anchored by `synth_acntpc` and its `vars[]`/`synth_attrs[]` tables.
- The driver uses `spk_serial_io_ops` for the generic transport hooks but bypasses generic immediate output with custom port polling based on `SYNTH_WRITABLE` and `SYNTH_FULL` from `speakup_acnt.h`.

## Control Flow
- Probe either honors a forced I/O port or scans the small port list, reserves the region, checks for the Accent signature bits, and marks the synth alive when the expected status is found.
- The catch-up loop drains Speakup's speech buffer while respecting flush requests, skipping non-Latin-1 characters, polling the device until writable, inserting `PROCSPEECH` when a time budget expires at word boundaries, and using the `FULL`, `DELAY`, and `JIFFY` variables to decide when to sleep.

## Dependencies
- Depends on the core Speakup buffering and variable APIs, the shared serial transport helpers for interrupt teardown, and the Accent-specific status macros in `speakup_acnt.h`.
- It also assumes the hardware exposes the expected signature and status bits at the scanned I/O locations, since the probe is entirely magic-value driven.

## Integration Points
- Integrates with the generic synth-registration path through `module_spk_synth(synth_acntpc)` and with the shared sysfs variable layer through `spk_var_show()`/`spk_var_store()`.
- Within the larger subsystem it is one of the drivers that consumes the core speech buffer directly instead of relying on the generic `spk_do_catch_up()` implementation.

## Risks
- The direct port probe and signature matching are fragile and hardware-specific, and failures can leave users with `-ENODEV` even when the transport layer itself is otherwise fine.
- Its polling loops and word-boundary pacing are timing-sensitive; if writable/full semantics are wrong, speech can stall or truncate without tripping a generic transport timeout path.

## Test/Build Signals
- Probe success is logged with the selected I/O region and driver version, and normal runtime behavior should expose the `acntpc` sysfs directory plus responsive speech output.
- Build confidence comes from the driver compiling against the shared Speakup var/transport interfaces and from its probe/release paths cleanly balancing region acquisition and release.
