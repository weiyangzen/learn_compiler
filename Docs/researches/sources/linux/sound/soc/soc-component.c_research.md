# Research: sources/linux/sound/soc/soc-component.c

## Purpose
This file implements ASoC component helper APIs for clocks, PLLs, jack registration, module/lifecycle callbacks, compressed audio delegation, register I/O, PCM operation dispatch, runtime PM, and rollback marking.

## Important APIs/Data Structures
- `soc_component_ret()` and `soc_component_ret_reg_rw()` standardize component error logging.
- Mark macros (`soc_component_mark_push/pop/match`) track which operations succeeded for rollback.
- Exported APIs include `snd_soc_component_set_sysclk()`, `snd_soc_component_set_pll()`, `snd_soc_component_get_kcontrol()`, `snd_soc_component_set_jack()`, compressed ops wrappers, register I/O helpers, field helpers, and async-complete/test-bits helpers.
- PCM dispatch helpers call component driver callbacks for prepare, hw_params, hw_free, trigger, pointer, delay, ioctl, copy, page, mmap, runtime PM, and ack.

## Control Flow
Most helpers check for an optional driver callback, invoke it if present, then wrap the return. Register access uses regmap when available and falls back to legacy driver read/write under `io_mutex`. Update-bits uses regmap check/async variants or a locked read/modify/write fallback. PCM and compressed paths iterate runtime components, call matching callbacks, and use marks so rollback/free paths only undo completed work.

## Dependencies
Depends on Linux module/runtime-PM/bitops support, regmap when enabled, ALSA PCM/compress structures, and ASoC runtime iteration macros. It calls `snd_soc_card_get_kcontrol()` from `soc-card.c`.

## Integration Points
SoundWire headset helpers use `snd_soc_component_set_jack()`. AC97 GPIO code uses component register read/write/update helpers. `soc-compress.c` delegates component compressed operations through this file.

## Risks
Several helpers intentionally use the first component callback that exists (`pointer`, `ioctl`, `copy`, `page`, `mmap`), which can be ambiguous on multi-component runtimes. `snd_soc_component_compr_get_caps()` and related helpers return through `component` after a loop; callers rely on at least one component being iterated. Mark fields support only one tracked stream per operation.

## Test/Build Signals
Build coverage spans many ASoC configurations, including optional regmap. Runtime signals include balanced module get/put, no stale rollback marks, correct register I/O errors, and successful delegation from PCM/compress core paths.
