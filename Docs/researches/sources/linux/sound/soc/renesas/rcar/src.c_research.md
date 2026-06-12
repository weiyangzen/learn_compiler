# Research: sources/linux/sound/soc/renesas/rcar/src.c

## Purpose
`src.c` implements the Sampling Rate Converter block. It configures rate conversion, synchronous runtime rate changes, SRC BUSIF settings, DMA attachment, overflow/underflow IRQ handling, and ALSA controls for dynamic SRC rates.

## Important APIs/Data Structures
- `struct rsnd_src` stores the SRC module, attached DMA module, sync-convert controls, current sync rate, and IRQ.
- `rsnd_src_probe()` discovers SRC nodes, IRQs, clocks, and initializes modules.
- `rsnd_src_get_rate()` reports input or output rate based on playback/capture and conversion state.
- `rsnd_src_init_convert_rate()` programs conversion registers and ADG timing.
- `rsnd_src_set_convert_rate()` updates `SRC_IFSVR` gradually for synchronous conversion.
- `rsnd_src_ops` provides DMA request, probe, init/quit, start/stop, IRQ, pcm_new, status, and debug callbacks.

## Control Flow
Probe counts SRC nodes, maps fixed indexes, parses IRQs, gets `src.N` clocks, and initializes modules. Per-stream probe requests the IRQ and attaches DMA. Runtime init resets sync state, powers the block, toggles reset, configures conversion rates and BUSIF registers, sets ADG timing, and clears status. Start enables SRC output/input control, with a DVC-related workaround. IRQ enable writes SRC and SCU system interrupt masks. Interrupts check SCU status under the core lock, clear status, and stop the PCM stream on xrun. PCM control creation exposes SRC rate switch and target rate controls except unsupported capture-with-CMD cases.

## Dependencies
SRC depends on OF IRQ, DMA, ADG timing, core runtime channel/rate helpers, DPCM conversion metadata, kcontrol helpers, and SCU register mappings. It queries stream direction and DVC/CMD presence from the connected module list.

## Integration Points
DAI parsing connects SRC nodes before CTU/MIX/DVC/SSI. ADG uses SRC input/output rates for timing selection; other modules use `rsnd_src_get_in_rate()` and `rsnd_src_get_out_rate()`. DMA may attach at SRC when the path includes conversion. Debugfs dumps SRC and SCU status/control regions.

## Risks
Conversion table selection is hard-coded by SRC id, channel count, and Gen3 E3 exception. Unsupported ratios above 6x and unsupported multi-channel SRC units report errors at runtime. Synchronous conversion updates `SRC_IFSVR` in 1% steps and ignores overflow errors as a workaround, which can mask real faults. IRQ is mandatory in probe for available SRC nodes.

## Test/Build Signals
Build should validate table sizes and register aliases. Runtime tests should cover no-conversion, fixed conversion through DPCM, sync conversion control changes during playback/capture, SRC ids with different channel limitations, IRQ overflow/underflow handling, DMA attachment, and debugfs status. Boundary rates around 8 kHz, 44.1/48 kHz families, 192 kHz, and 6x conversion ratios are important.
