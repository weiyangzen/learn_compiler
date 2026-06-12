# Research: sources/linux/sound/soc/sti/sti_uniperif.c

## Purpose
`sti_uniperif.c` is the common ST STI uniperipheral ASoC platform driver. It matches device tree compatibles to player/reader instances, allocates the shared `struct uniperif`, configures common TDM and DMA behavior, registers the DAI/component, and delegates stream-specific behavior to `uniperif_player.c` or `uniperif_reader.c`.

## Important APIs/Data Structures
- `struct sti_uniperiph_dev_data` maps compatible strings to instance ID, IP version, stream direction, DAI name, and type flags.
- `sti_uniperiph_reset()`, `sti_uniperiph_set_tdm_slot()`, `sti_uniperiph_fix_tdm_chan()`, `sti_uniperiph_fix_tdm_format()`, `sti_uniperiph_get_tdm_word_pos()`, `sti_uniperiph_dai_hw_params()`, `sti_uniperiph_dai_set_fmt()`, and `sti_uniperiph_dai_probe()` are common helpers declared in `uniperif.h`.
- `sti_uniperiph_data` binds one platform device, one DAI descriptor, and one `sti_uniperiph_dai` runtime bundle.

## Control Flow
Probe allocates private data and one DAI descriptor, then `sti_uniperiph_cpu_dai_of()` matches device data, maps registers, computes FIFO physical address, gets IRQ, chooses PCM versus TDM mode based on `st,tdm-mode`, and invokes `uni_player_init()` or `uni_reader_init()`. It then fills stream capabilities from `uni->hw`, registers the component, and registers generic DMAengine PCM. Common DAI probe sets DMA target address and width. Common suspend requires the hardware state to be stopped before selecting sleep pinctrl; resume calls player-specific resume for playback and restores default pinctrl.

## Dependencies
The file depends on platform, OF match, pinctrl PM, DMAengine PCM, ASoC DAI/component APIs, and the register macros/types in `uniperif.h`. It expects compatible-specific device tree nodes with memory and IRQ resources.

## Integration Points
It owns the platform-driver registration for all STI uniperipheral compatible strings. Player and reader files plug in their `dai_ops` and hardware capabilities through `uni->dai_ops` and `uni->hw`. Machine drivers interact through standard DAI format, sysclk, TDM slot, hw_params, and trigger callbacks.

## Risks
Only one DAI is allocated per platform device. The TDM mode switch depends only on presence of `st,tdm-mode`, not its string content. Frame-size validation relies on bit-mask logic for allowed byte sizes. Suspend refuses to proceed unless the stream is stopped, so system PM can fail if userspace leaves a stream active.

## Test/Build Signals
Build with `CONFIG_SND_SOC_STI`. Runtime checks should probe all supported compatibles, verify PCM versus TDM mode selection, validate TDM slot constraints, confirm DMA maxburst values, and exercise suspend/resume with stopped and active streams.
