# Research: sources/linux/sound/soc/renesas/rcar/ssi.c

## Purpose
`ssi.c` implements Serial Sound Interface modules. It handles serial format setup, master clock generation through ADG, shared-pin parent SSI routing, multi-SSI/TDM behavior, DMA and PIO transfer modes, IRQ handling, and SSI device-tree parsing.

## Important APIs/Data Structures
- `struct rsnd_ssi` stores module state, cached SSICR/SSIWSR fields, runtime channel/rate, IRQ, user count, and PIO byte counters.
- `rsnd_ssi_probe()` discovers SSI nodes, clocks, IRQs, `shared-pin`, `no-busif`, and `pio-transfer` properties.
- `rsnd_ssi_clk_query()` finds a usable SSI main clock for rate/channel/slot-width combinations.
- `rsnd_ssi_init()`, `rsnd_ssi_start()`, `rsnd_ssi_stop()`, and `rsnd_ssi_quit()` implement common SSI lifecycle.
- `rsnd_ssi_pio_ops` and `rsnd_ssi_dma_ops` split PIO and DMA behavior.
- `rsnd_parse_connect_ssi()` connects SSI nodes into DAI streams and assigns multi-lane module slots.

## Control Flow
Probe creates SSI modules and selects DMA or PIO ops. DAI parsing connects the first SSI as `RSND_MOD_SSI` and additional lane SSI modules as `RSND_MOD_SSIM1..3`. On pcm_new, shared-pin clock-master streams may attach a parent SSI. Runtime init starts master clocks when needed, increments user count, powers the module, computes SSICR/SSIWSR fields from DAI format, TDM mode, data width, DMA/PIO mode, and writes registers. Start sets EN unless SSIU or parent logic owns it. Stop waits for data/idle bits and disables EN. DMA probe attaches DMA; PIO interrupts move one 32-bit word per interrupt and update period elapsed state. IRQ handling reports DMA over/under-run, runs PIO transfers, checks SSIU BUSIF errors, clears status, and stops on xrun.

## Dependencies
SSI depends on ADG clock selection, SSIU BUSIF error handling, DMA attachment, OF IRQ, DAI format state from core, PCM runtime formats, and pseudo-register mappings. It uses `simple_card_utils` format constants indirectly through ASoC DAI format handling.

## Integration Points
Core DAI parsing and lifecycle dispatch use SSI as the required endpoint for streams. SSIU configures BUSIF and multi-SSI start/stop around SSI. DMA may be attached by SSI or bypass BUSIF depending on `rsnd_ssi_use_busif()`. ADG is programmed for master clocks. Debugfs prints clock/provider state, pin sharing, TDM status, user count, and SSI registers.

## Risks
Shared-pin and parent SSI status are special-cased to avoid double-start bugs, making lifecycle changes risky. PIO fallback mutates `mod->ops` after DMA failure and re-probes the stream. TDM split forces 32-bit SSICR width and interacts with SSIU TDM mode. `request_irq()` uses manual flags because SSI probe can be called repeatedly with MIX/fallback. Clock master mode requires all parent/child users to agree on rate and channel count.

## Test/Build Signals
Build should cover both PIO and DMA ops and all SSICR bit definitions. Runtime tests should include playback/capture DMA, forced PIO, DMA fallback, shared-pin SSI1/2/4/8/9 cases, multi-SSI lanes, TDM extend and split, 8/16/24/32-bit formats, master and consumer clock modes, IRQ xrun handling, and debugfs register visibility.
