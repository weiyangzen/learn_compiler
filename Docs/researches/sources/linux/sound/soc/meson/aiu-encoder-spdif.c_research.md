# Research: sources/linux/sound/soc/meson/aiu-encoder-spdif.c

## Purpose
This file implements the AIU SPDIF encoder DAI operations. It controls SPDIF hold/divider state, PCM sample formatting, IEC958 channel-status words, and SPDIF master-clock setup for Meson AIU playback.

## Important APIs and Data Structures
The exported DAI ops object is `aiu_encoder_spdif_dai_ops`. Important functions include `aiu_encoder_spdif_trigger()`, `aiu_encoder_spdif_hw_params()`, `aiu_encoder_spdif_hw_free()`, `aiu_encoder_spdif_startup()`, `aiu_encoder_spdif_shutdown()`, and `aiu_encoder_spdif_setup_cs_word()`.

The file uses `AIU_CS_WORD_LEN` for the 4-byte IEC958 consumer status generated from ALSA PCM hw params and `AIU_958_INTERNAL_DIV` for the fixed internal clock divider.

## Control Flow
Startup reparents the SPDIF MCLK selector to the dedicated SPDIF master clock and bulk-enables SPDIF clocks. `hw_params` disables the SPDIF divider, programs 16- or 32-bit sample mode, writes the IEC958 channel status for left and right channels, sets the internal divider bits, sets MCLK to `rate * 128 * AIU_958_INTERNAL_DIV`, then reenables the divider. Trigger releases hold on start/resume/pause-release and asserts hold on stop/suspend/pause-push. `hw_free` disables the divider and shutdown disables clocks.

## Dependencies
The file depends on common clock APIs, ASoC DAI/PCM helpers, IEC958 helper `snd_pcm_create_iec958_consumer_hw_params()`, bitfield helpers, and `aiu.h` register definitions.

## Integration Points
`aiu.c` assigns these ops to the `SPDIF Encoder` DAI and routes `SPDIF Encoder Playback` from the `SPDIF SRC SEL` DAPM mux. The FIFO source can be SPDIF FIFO or I2S FIFO depending on `AIU_I2S_MISC`.

## Risks
Only 16-bit and 32-bit physical widths are accepted. The startup code assumes using the dedicated SPDIF MCLK is sufficient even when the source FIFO is I2S, relying on platform PLL synchronization. Trigger only controls hold state; FIFO enable is handled by the separate FIFO DAI. Channel-status generation must stay consistent with ALSA IEC958 expectations.

## Test and Build Signals
Build signals include AIU module compilation with `SND_PCM_IEC958`. Runtime signals include successful clock reparenting, correct MCLK rates for 32-192 kHz SPDIF rates, valid IEC958 channel status on receivers, hold asserting on stop, and no unsupported-width streams reaching hardware programming.
