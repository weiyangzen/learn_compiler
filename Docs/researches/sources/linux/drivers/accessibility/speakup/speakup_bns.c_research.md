# Research: sources/linux/drivers/accessibility/speakup/speakup_bns.c

## Purpose
- Implements Speakup support for Braille 'N Speak synthesizers as a mostly data-driven tty-backed synth module.
- Its main job is to publish the device's command vocabulary, defaults, and sysfs-tunable variables while deferring transport and buffering behavior to shared Speakup helpers.

## Important APIs/Data Structures
- The core objects are `synth_bns`, the `vars[]` table for caps/rate/pitch/volume/tone/direct settings, and the synth-specific attribute group.
- Runtime callbacks come almost entirely from shared helpers: `spk_ttyio_synth_probe()`, `spk_ttyio_release()`, `spk_ttyio_synth_immediate()`, `spk_do_catch_up()`, and `spk_synth_flush()`.

## Control Flow
- There is no custom probe or catch-up logic: module registration exposes the synth descriptor, the tty backend opens the configured device, and generic catch-up drains the core speech buffer using the format strings in `vars[]`.
- Sysfs writes to BNS variables are routed through the common `spk_var_store()` path and immediately affect subsequent command formatting.

## Dependencies
- Depends on the shared tty transport backend, generic synth buffering helpers, and the common variable/sysfs plumbing from the core module.
- It also assumes the BNS device understands the literal control strings embedded in `vars[]` and `init`.

## Integration Points
- This file is representative of the simplest Speakup synth modules: it mainly contributes a `spk_synth` descriptor and parameter tables and lets the common infrastructure do the rest.
- It therefore integrates tightly with `kobjects.c` for per-synth attributes and `spk_ttyio.c` for all actual device I/O.

## Risks
- Because there is almost no device validation logic, incorrect device selection or protocol drift will usually appear as silent nonfunctional speech rather than a rich probe failure.
- The driver is also fully dependent on the tty backend's line discipline and flow-control behavior for correctness.

## Test/Build Signals
- Expected runtime signal is that selecting `bns` brings up a tty-backed synth with the declared sysfs variables and usable speech output.
- Build signal is straightforward module compilation and successful binding of its attribute names and variable IDs into the shared infrastructure.
