# Research: sources/linux/sound/soc/meson/axg-tdm-interface.c

## Purpose
This file implements the AXG TDM interface DAIs. It manages TDM slot masks, stream constraints, master/slave clocking, bit/sample clock programming, DAI format handling, trigger start/stop of attached formatters, loopback DAI support, and component bias-level MCLK management.

## Important APIs and Data Structures
`struct axg_tdm_iface` and `struct axg_tdm_stream` are declared in `axg-tdm.h`. Exported API `axg_tdm_set_tdm_slots()` stores TX/RX masks and updates DAI channel/format capabilities based on slot count/width.

Important functions include `axg_tdm_iface_set_sysclk()`, `axg_tdm_iface_set_fmt()`, `axg_tdm_iface_startup()`, `axg_tdm_iface_hw_params()`, `axg_tdm_iface_hw_free()`, `axg_tdm_iface_trigger()`, `axg_tdm_iface_probe_dai()`, `axg_tdm_iface_remove_dai()`, and `axg_tdm_iface_probe()`.

## Control Flow
Probe allocates `struct axg_tdm_iface`, duplicates the static DAI driver array so per-instance slot parsing can mutate channel/format limits, obtains sclk/lrclk and optional mclk, and registers pad plus loopback DAIs. DAI probe allocates `axg_tdm_stream` objects for available playback/capture widgets.

Machine-card init calls `axg_tdm_set_tdm_slots()` to provide masks, slots, and slot width. Startup checks that the selected direction has slots and applies either component-wide rate symmetry or a maximum rate derived from `MAX_SCLK / (slots * slot_width)`. `hw_params` validates format/slot constraints, records stream parameters, programs sclk/lrclk when CPU is clock provider, and applies continuous-clock settings. Trigger starts/stops the stream, causing attached formatters to enable/disable.

## Dependencies
The file depends on common clock APIs, ASoC DAI/component APIs, PCM parameter helpers, platform/OF APIs, and shared TDM stream helpers from `axg-tdm-formatter.c`.

## Integration Points
`axg-card.c` calls `axg_tdm_set_tdm_slots()` for TDM BEs and loopback links. TDM formatter drivers attach to streams allocated here and are started by this DAI's trigger. The platform driver matches `amlogic,axg-tdm-iface`.

## Risks
Slot masks are required before stream startup; missing masks fail with "interface has not slots". CPU-master mode requires an MCLK, while slave mode can omit it. The code enforces I2S/left/right-justified formats to at most two slots but allows DSP modes for larger TDM. MCLK divisibility is checked when an explicit MCLK rate is set; impossible clock trees fail at hw_params.

## Test and Build Signals
Build signals include `SND_MESON_AXG_TDM_INTERFACE` compiling with formatter symbols. Runtime signals include successful probe with duplicated DAI drivers, correct channel maxima after slot parsing, rate constraints respecting maximum sclk, expected sclk/lrclk rates and phases in CPU-master mode, formatter start/stop on triggers, and loopback capture routes working.
