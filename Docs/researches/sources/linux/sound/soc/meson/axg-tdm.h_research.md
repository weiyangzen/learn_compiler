# Research: sources/linux/sound/soc/meson/axg-tdm.h

## Purpose
This header defines shared AXG TDM constants, interface/stream data structures, clock polarity helpers, stream lifecycle declarations, and the TDM slot configuration API used by the AXG card, interface, and formatter drivers.

## Important APIs and Data Structures
Constants include `AXG_TDM_NUM_LANES`, `AXG_TDM_CHANNEL_MAX`, and `AXG_TDM_FORMATS`. `struct axg_tdm_iface` stores interface clocks, requested MCLK rate, DAI format, slot count/width, and current rate for component-wide symmetry. `struct axg_tdm_stream` stores the owning interface, attached formatter list, lock, stream channel/width fields, lane masks, ready state, and continuous-clock state.

Inline helpers `axg_tdm_lrclk_invert()` and `axg_tdm_sclk_invert()` translate ASoC DAI format bits to clock phase decisions. Declared APIs include stream allocation/free/start/stop/reset/continuous-clock control and `axg_tdm_set_tdm_slots()`.

## Control Flow
The header has no standalone control flow. The TDM interface allocates streams, the machine driver configures slots, and formatter drivers attach to streams and use the stored parameters during DAPM power events.

## Dependencies
The header includes Linux clock/regmap and ALSA PCM/ASoC/DAI headers because its structs and inline helpers use those types and macros.

## Integration Points
`axg-card.c` uses the slot API. `axg-tdm-interface.c` owns `struct axg_tdm_iface` and stream allocation. `axg-tdm-formatter.c` and formatter implementations use `struct axg_tdm_stream` and clock inversion helpers.

## Risks
The struct fields are shared across several drivers; changing semantics can desynchronize interface and formatter behavior. Clock inversion helpers encode assumptions about I2S and ASoC inversion flags, directly affecting bit alignment. Slot/lane constants bound DT mask parsing and channel distribution.

## Test and Build Signals
Build signals include all AXG TDM files compiling with this header. Runtime signals include correct clock phase for all supported DAI formats, valid stream state observed by formatters, and slot masks limiting channels/formats as expected.
