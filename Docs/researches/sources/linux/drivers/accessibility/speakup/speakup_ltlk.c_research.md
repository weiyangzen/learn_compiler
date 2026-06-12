# Research: sources/linux/drivers/accessibility/speakup/speakup_ltlk.c

## Purpose
- Implements Speakup support for LiteTalk/DoubleTalk LT devices as a tty-backed synth with interrogation support and synth-side indexing.
- It is structurally similar to the DoubleTalk PC driver but delegates transport to the tty line discipline rather than direct port access.

## Important APIs/Data Structures
- The main local routines are `synth_probe()` and `synth_interrogate()`, anchored by the `synth_ltlk` descriptor, its `vars[]` command table, and the indexing descriptor.
- Transport and buffered output come from `spk_ttyio_synth_probe()`, `spk_ttyio_release()`, `spk_ttyio_synth_immediate()`, `spk_do_catch_up()`, and `spk_synth_flush()`.

## Control Flow
- Probe runs the tty backend and then sends the standard interrogation command `"\x18\x01?"`, reading bytes until the end marker and extracting a ROM version string for logging.
- Once active, all routine speech output is handled by the generic catch-up helper, with synth-specific behavior driven mostly by the command strings in `vars[]` and the exposed indexing command format.

## Dependencies
- Depends on the tty transport backend, on `speakup_dtlk.h` constants for the shared command vocabulary, and on the core var/sysfs infrastructure.
- It also assumes the LiteTalk firmware responds to the DoubleTalk-style interrogation sequence and indexing commands.

## Integration Points
- The driver bridges the shared DoubleTalk-family protocol conventions into the tty-backed world, giving the core read-all logic access to indexing on external serial hardware.
- Its sysfs variables and indexing contract align it closely with `speakup_dtlk.c`, even though the transport layer is different.

## Risks
- Interrogation parsing is intentionally small and only logs the ROM version, so partial or variant replies can leave limited diagnostics when the device behaves unexpectedly.
- As with other thin tty-backed drivers, successful operation also depends heavily on the line-discipline backend and serial adapter behavior.

## Test/Build Signals
- Runtime success is visible as a ROM-version log during probe plus normal speech and working synth indexing after activation.
- Build confidence comes from clean compilation against the shared tty and DoubleTalk-family interfaces.
