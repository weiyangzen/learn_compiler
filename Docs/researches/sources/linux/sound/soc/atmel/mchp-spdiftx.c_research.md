# Research: sources/linux/sound/soc/atmel/mchp-spdiftx.c

## Purpose
This file implements the Microchip S/PDIF transmitter ASoC CPU DAI. It supports playback-only PCM, programs S/PDIF channel status and user data, configures transmitter mode based on PCM format/rate, and registers a DMAengine PCM playback path.

## Important APIs and Data Structures
- `struct mchp_spdiftx_dev` stores playback DMA data, mixer/control cache, saved suspend IRQ mask, regmap, clocks, and device pointer.
- `struct mchp_spdiftx_mixer_control` contains the IEC958 channel-status bytes, user-data bytes, and a spinlock protecting updates.
- `mchp_spdiftx_ctrls` exposes IEC958 playback channel-status, mask, and subcode controls.
- `mchp_spdiftx_dai_ops` handles startup reset, shutdown IRQ disable, trigger, `hw_params()`, and `hw_free()`.

## Control Flow
Probe maps registers, initializes regmap, requests IRQ, gets `pclk` and `gclk`, initializes the control lock and default channel-status bytes, enables runtime PM, sets the DMA data register address, registers DMAengine PCM, and registers the DAI. Startup resets and clears FIFO. `hw_params()` rejects capture, refuses reconfiguration while TX is enabled, selects mono/dual mode, sample width, endian, DMA burst chunk, AES3 sample-frequency bits, sets `gclk` to sample rate times the S/PDIF ratio, writes channel status, and programs MR. Trigger start enables TX and error IRQs; stop disables TX and IRQs. IRQ handling reports underrun/overflow and writes pending channel-status/user-data blocks when hardware signals readiness.

## Dependencies
The file depends on ASoC, DMAengine PCM, regmap, common clocks, runtime PM, spinlocks, and ALSA IEC958 constants. Device-tree matching binds the platform device.

## Integration Points
The compatible string is `microchip,sama7g5-spdiftx`. Userspace can update IEC958 channel status and subcode controls; when TX is running the driver defers hardware writes until readiness interrupts. DMAengine playback writes to `SPDIFTX_CDR` with 4-byte bus width.

## Risks
Control updates and trigger transitions share a spinlock because writing S/PDIF metadata while active is timing sensitive. Sample-rate support is explicit; unsupported rates fail `hw_params()`. Runtime PM clock handling and direct `gclk` reprogramming must remain coordinated. The control definition for the playback mask has unusual access-field formatting, so build warnings or parser issues should be watched when editing nearby code.

## Test and Build Signals
Build validation should compile the S/PDIF TX driver and IEC958 control definitions. Runtime checks should cover playback formats from 8 to 32 bits, mono and stereo modes, channel-status/subcode updates before and during playback, underrun/overflow interrupt messages, and suspend/resume regcache restore.
