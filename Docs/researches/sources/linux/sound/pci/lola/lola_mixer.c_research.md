# Research: sources/linux/sound/pci/lola/lola_mixer.c

## Purpose

`lola_mixer.c` discovers pin and mixer widgets, initializes analog and digital gain state, manages input sample-rate converter switches, and creates ALSA mixer controls for Lola boards.

## Important APIs and Data Structures

- `lola_init_pins` and `lola_init_pin` validate pin widgets and cache analog amp capabilities in `struct lola_pin`.
- `lola_init_mixer_widget` maps the BAR1 mixer array and computes source/destination masks and offsets for the matrix.
- `lola_setup_all_analog_gains`, `lola_set_src_config`, and helper functions program analog volumes, digital source gains, and SRC state.
- ALSA controls include analog playback/capture volume, digital SRC capture switch, digital capture volume, and digital playback volume.
- `struct lola_mixer_array` is an MMIO layout with gain-enable bitmaps and 32-by-32 gain registers.

## Control Flow

Probe initializes pin metadata, then the mixer widget is parsed if present. `lola_create_mixer` adds ALSA controls and calls `init_mixer_values`, which enables all capture SRCs, clears the mixer matrix, notifies firmware of destination changes, sets digital source gains to 0 dB, and creates default capture/output routing. Runtime control callbacks read or write MMIO gain state and notify firmware via Lola-specific verbs.

## Dependencies

The file depends on ALSA control APIs, `vmalloc` for a saved mixer array, MMIO helpers, codec verbs from `lola.c`, and register/structure definitions from `lola.h`. It assumes stream and pin counts have already been parsed.

## Integration Points

`lola.c` calls `lola_init_pins`, `lola_init_mixer_widget`, `lola_create_mixer`, `lola_free_mixer`, and reset-time helpers. PCM setup indirectly depends on `lola_set_src_config` for capture SRC configuration. ALSA mixer users interact with the controls created here.

## Risks

Mixer masks and offsets are derived from hardware capability fields; invalid separation values could address the wrong MMIO matrix slots, so size checks are important. The destination matrix control code is compiled out as buggy, leaving only default matrix initialization and source gain controls. Several callbacks program hardware while holding ALSA control context, so codec flush and command failures must propagate correctly.

## Test and Build Signals

Build should include `lola_mixer.o` unconditionally for the driver. Runtime signals include successful creation of analog controls on all-analog adapters, SRC control only when `input_src_caps_mask` is nonzero, default digital gain at 0 dB, and no `Invalid mixer widget size` or pin `Invalid wcaps` errors during probe.
