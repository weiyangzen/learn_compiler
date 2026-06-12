# Research: sources/linux/sound/soc/meson/axg-toddr.c

## Purpose
Provides the Amlogic AXG-family TODDR capture FIFO frontend DAI. It captures samples from selectable internal audio sources into memory through the shared AXG FIFO PCM layer.

## Important APIs/data structures
Main objects are `snd_soc_dai_driver` variants, component drivers, DAPM mux widgets/routes, and `axg_fifo_match_data`. Register fields include TODDR type, MSB/LSB sample position, resample select, signed extension, ping-pong mode, sync channel, force finish, and source select.

## Control flow
`startup()` enables `pclk`, disables resampling, forces signed data, and selects single-buffer mode. `hw_params()` maps physical width to FIFO packing type and writes bit positions. G12A/SM1 paths use `g12a_fifo_pcm_hw_params`; G12A startup also sets channel sync, and prepare toggles force-finish to reset the write pointer.

## Dependencies
Depends on local `axg-fifo.h`, regmap, clk, ASoC DAI/component callbacks, and PCM parameter helpers. PCM open/close/pointer/trigger behavior is delegated to the AXG FIFO layer.

## Integration points
OF compatibles `amlogic,axg-toddr`, `amlogic,g12a-toddr`, and `amlogic,sm1-toddr` select mux width, threshold field, component callbacks, and DAI ops. DAPM exposes input muxes from 8 or 16 internal sources.

## Risks
Incorrect source select field or threshold range breaks capture on SoC variants. Only 8/16/32-bit physical widths are accepted. Clock enable/disable pairing is critical.

## Test/build signals
Build confirms AXG FIFO interfaces are available. Runtime signals include successful capture PCM creation, valid source mux controls, and capture at supported packed widths/rates.
