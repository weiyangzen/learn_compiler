# Research: sources/linux/drivers/accessibility/speakup/speakup_acntsa.c

## Purpose
- Implements Speakup support for the Accent SA external/serial synthesizer using the tty-based transport backend instead of direct port polling.
- It mainly supplies the Accent SA command vocabulary and startup/probe policy while delegating most transport behavior to `spk_ttyio.c` and generic catch-up helpers.

## Important APIs/Data Structures
- The key elements are the `synth_acntsa` descriptor, the Accent-specific `vars[]` table, the synth sysfs attribute group, and the local `synth_probe()` wrapper.
- Transport callbacks come from `spk_ttyio_ops`, `spk_ttyio_synth_probe()`, `spk_ttyio_synth_immediate()`, and `spk_ttyio_release()`, while `spk_do_catch_up()` and `spk_synth_flush()` provide generic buffered speech behavior.

## Control Flow
- Probe delegates to the tty transport, then sends `"\033=R\r"` to reset or identify the device and waits briefly before declaring the synth usable.
- Once active, runtime control is largely data driven: sysfs writes adjust `vars[]`, generic catch-up drains the core speech buffer, and the tty backend handles open, write, receive, and release semantics.

## Dependencies
- Depends on the generic Speakup var/sysfs layer, the tty transport backend, and the Accent protocol constants and format strings shared with the PC variant.
- It also relies on the chosen tty device supporting hardware flow control well enough for the line-discipline based transport to behave like a synth link.

## Integration Points
- This driver is a thin adapter between Accent-specific command strings and the reusable tty-based transport path used by several serial external synths.
- It contributes the `acntsa` synth directory under the main Speakup sysfs tree and is selectable through the same synth-loading mechanisms as the other modules.

## Risks
- Because most behavior is delegated, failures tend to be transport or device-compatibility issues rather than local logic bugs, but the minimal probe makes it easy to mark the synth alive without a rich hardware interrogation path.
- The driver also shares the broader tty backend risks around line-discipline setup, tty naming, and hardware-flow-control negotiation.

## Test/Build Signals
- Expected runtime signals are successful tty-based probe, the brief reset command exchange, and working speech output through the `acntsa` synth without additional device-specific warnings.
- Build confidence comes from the module compiling cleanly against the common tty transport and sysfs attribute helpers.
