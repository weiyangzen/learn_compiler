# Research: sources/linux/sound/soc/sti/uniperif_player.c

## Purpose
`uniperif_player.c` implements playback behavior for STI uniperipheral audio blocks. It supports HDMI/S/PDIF IEC958 playback, PCM output, and TDM playback, including clock adjustment controls, channel-status controls, underflow handling, and stream start/stop logic.

## Important APIs/Data Structures
- `uni_player_pcm_hw` defines playback PCM constraints for non-TDM player modes.
- `uni_player_dai_ops` provides startup, shutdown, prepare, probe, trigger, hw_params, set_fmt, set_sysclk, and set_tdm_slot operations.
- ALSA controls include IEC958 channel status and `PCM Playback Oversampling Freq. Adjustment`.
- `uni_player_init()` initializes player state, hardware capabilities, syscon glue fields, clock, IRQ, controls, and default register state.
- `uni_player_resume()` is exported for common component resume.

## Control Flow
Startup records the active substream and installs TDM constraints when needed. `set_sysclk` programs the player clock unless TDM mode or clock input mode bypasses it. Prepare validates the stopped state, computes FIFO trigger limits, configures mode-specific registers for IEC958, PCM, or TDM, applies DAI polarity/format settings, and resets the hardware. Trigger start enables the clock, clears and enables interrupts, resets the block, selects PCM-data operation, updates IEC958 status if relevant, and marks the state started. Trigger stop turns the operation off, resets, masks interrupts, disables the clock, and marks stopped. IRQ handling stops the PCM stream on FIFO/DMA errors unless underflow recovery is enabled.

## Dependencies
The file depends on common STI types/macros from `uniperif.h`, common helper functions from `sti_uniperif.c`, clock APIs, syscon/regmap fields for audio glue, and ALSA IEC958 control definitions.

## Integration Points
`sti_uniperif.c` calls `uni_player_init()` for playback compatibles and later uses `uni_player_resume()` during component resume. The player supplies its DAI ops through `uni->dai_ops` and its hardware constraints through `uni->hw`. Machine drivers configure format, clock, and TDM slots through standard ASoC callbacks.

## Risks
Clock adjustment writes back the achieved ppm adjustment, so userspace may not read exactly what it wrote. Underflow recovery behavior differs by hardware version and can leave state in `UNIPERIF_STATE_UNDERFLOW` until recovery IRQ. IEC958 status updates are protected by both mutex and spinlock paths, so lock ordering must remain stable. Trigger-limit validation contains subtle parity constraints and should be audited with edge-case frame sizes.

## Test/Build Signals
Runtime tests should cover PCM, HDMI/S/PDIF, and TDM playback; IEC958 control get/put; clock adjustment limits; IRQ handling for FIFO/DMA errors; underflow recovery on supported revisions; suspend/resume through `uni_player_resume()`; and stop-on-shutdown behavior.
