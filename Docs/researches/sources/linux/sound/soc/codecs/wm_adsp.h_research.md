# Research: sources/linux/sound/soc/codecs/wm_adsp.h

## Purpose

`wm_adsp.h` declares the shared Wolfson/Cirrus DSP integration interface used by ASoC codec drivers. It exposes `struct wm_adsp`, DAPM/control helper macros, firmware-file wrappers, DSP lifecycle APIs, IRQ handlers, and compressed-audio helper APIs.

## Important APIs/Data Structures

- `struct wm_adsp` embeds `struct cs_dsp` and adds ASoC-specific metadata: part name, firmware filename override, system name, suffix override, component pointer, firmware selection, firmware policy flags, preload state, boot work, callback hooks, compressed stream lists, buffer lists, and fatal-error state.
- `WM_ADSP1`, `WM_ADSP2`, `WM_ADSP2_PRELOAD_SWITCH`, and `WM_ADSP_FW_CONTROL` are macros used by codec drivers to declare DAPM DSP widgets and firmware selection controls.
- `struct wm_adsp_fw_file` and `struct wm_adsp_fw_files` carry loaded firmware pointers and allocated filenames for `.wmfw` and `.bin` files.
- Return codes `WM_ADSP_COMPR_OK` and `WM_ADSP_COMPR_VOICE_TRIGGER` define special results from `wm_adsp_compr_handle_irq()`.
- Public prototypes cover ADSP1, ADSP2, and Halo initialization, component probe/remove, power/run/stop/hibernate, preloader controls, firmware enum get/put, compressed stream operations, direct coefficient reads/writes, and bus/watchdog IRQ handlers.

## Control Flow

- This header has no runtime control flow by itself.
- Codec drivers allocate and initialize `struct wm_adsp`, declare widgets and controls using the macros, then call the exported init/probe/power/compressed APIs from their own component and DAI paths.
- When KUnit is enabled, firmware request/release helpers and firmware-index lookup are declared for test access.

## Dependencies

- Cirrus DSP firmware framework headers: `cs_dsp.h` and `wmfw.h`.
- ALSA SoC component, DAPM, and compressed-driver headers.
- Kernel workqueue/list infrastructure is pulled indirectly by the included DSP and ALSA headers.

## Integration Points

- The macros in this header are intended to be embedded in codec DAPM widget/control arrays.
- `struct wm_adsp` is expected to live in a codec private-data array because firmware controls index DSPs through enum shift values.
- Compressed DAI implementations can delegate their operations to the `wm_adsp_compr_*` functions.
- IRQ handlers for ADSP2/Halo bus errors and Halo watchdog expiry can be wired directly from codec interrupt tables.

## Risks

- `struct wm_adsp` embeds `struct cs_dsp`; callers must initialize fields expected by both layers before calling init or power APIs.
- Firmware control macros depend on enum shift values matching DSP array indexes in component driver data.
- The preload macros encode DAPM widget names such as `<name> Preload` and `<name> Preloader`; naming mismatches break preloader controls.
- KUnit-only declarations are conditional, so production code must not depend on them.

## Test/Build Signals

- Build signal is successful compilation of codec drivers that include this header and link against `wm_adsp.c`.
- KUnit build signal is availability of the `EXPORTED_FOR_KUNIT_TESTING` functions used by `wm_adsp_fw_find_test.c`.
- Runtime validation is indirect through codec DSP probe, firmware selection controls, DAPM power events, and compressed capture operation.
