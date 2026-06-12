# Research: sources/linux/sound/soc/codecs/cros_ec_codec.c

## Purpose

`cros_ec_codec.c` is the ChromeOS Embedded Controller audio codec driver. It uses Chrome EC host commands to expose EC-backed digital microphone gain, I2S receive capture, and wake-on-voice capture/model-loading features as ASoC components. The platform driver registers two component/DAI pairs: one for EC I2S RX and one for Wake-on-Voice.

## Important APIs and Data Structures

The private state is `struct cros_ec_codec_priv`. It stores the parent `struct cros_ec_device`, EC capability flags, EC and AP shared-memory address ranges, DMIC probe state, I2S RX BCLK ratio, WoV enable state, shared-memory pointers and types for audio/model data, a DMA lock, an internal 64 KB WoV circular queue, PCM offset/substream state, delayed copy work, and an EC notifier.

`send_ec_host_command()` is the low-level transport helper. It allocates a `struct cros_ec_command`, fills command/version/sizes, copies outgoing payload, calls `cros_ec_cmd_xfer_status()`, and copies response data back to the caller.

DMIC control is exposed as `EC Mic Gain` using `dmic_get_gain()` and `dmic_put_gain()`. I2S RX DAI behavior is implemented by `i2s_rx_hw_params()`, `i2s_rx_set_bclk_ratio()`, `i2s_rx_set_fmt()`, and `i2s_rx_event()`. WoV behavior is implemented by shared-memory mapping helpers, the WoV circular queue helpers, the delayed `wov_copy_work()`, controls `Wake-on-Voice Switch` and `Hotword Model`, PCM component callbacks, and the EC host event notifier.

## Control Flow

`cros_ec_codec_platform_probe()` allocates `struct cros_ec_codec_priv`, reads optional EC shared-memory address data from OF, maps optional reserved AP shared memory, queries EC capabilities with `EC_CODEC_GET_CAPABILITIES`, resets I2S RX with `EC_CODEC_I2S_RX_RESET`, stores driver data, then registers the I2S RX component and the WoV component.

DMIC setup happens from both I2S and WoV component probes through `dmic_probe()`. An atomic guard ensures controls are added only once. It asks the EC for the maximum gain and, if supported, updates the dynamic max fields of the mixer control before adding `EC Mic Gain`.

I2S RX stream setup accepts only 48 kHz and 16-bit or 24-bit samples. It sends EC commands for sample depth and BCLK, with BCLK calculated from an explicit BCLK ratio when present or from `snd_soc_params_to_bclk()` otherwise. Format setup accepts only codec bit/frame consumer mode, normal bit/frame polarity, and I2S/right-justified/left-justified formats. DAPM power events send EC enable/disable commands.

WoV probe initializes the DMA lock, delayed copy work, and EC event notifier, then maps language and audio shared-memory regions when the EC advertises those capabilities. A host event containing `EC_HOST_EVENT_WOV` schedules `wov_copy_work()`. The worker reads audio either from EC-provided shared memory or from command responses, appends it to the circular queue, drains full periods into the runtime DMA buffer, calls `snd_pcm_period_elapsed()`, and reschedules itself while the EC indicates more work by returning `-EAGAIN`.

The hotword model control receives a bytes TLV payload, skips the TLV header, copies the model from user memory, hashes it with SHA-256, compares it with the EC's current model hash, and only uploads when changed. Upload uses shared memory when available or chunks the model through EC host commands.

## Dependencies

This file depends on Chrome EC platform data and command definitions from `<linux/platform_data/cros_ec_commands.h>` and `<linux/platform_data/cros_ec_proto.h>`, the cros_ec host event notifier, ASoC, PCM runtime helpers, OF/ACPI matching, optional OF reserved-memory mapping, SHA-256 hashing, delayed work, mutexes, and MMIO helpers for EC RAM shared memory. Device-tree compatible string is `google,cros-ec-codec`; ACPI ID is `GOOG0013`.

## Integration Points

Machine drivers can bind to DAI names `EC Codec I2S RX` and `Wake on Voice`, with stream names `I2S Capture` and `WoV Capture`. The I2S RX DAPM graph exposes `DMIC`, `I2S RX Enable`, and `I2S RX`. WoV registers its own PCM component operations and allocates VMALLOC PCM buffers through `wov_pcm_new()`. The parent device must provide `struct cros_ec_device` as driver data, and EC firmware must implement the relevant command groups for capabilities, DMIC, I2S RX, and WoV.

## Risks

The EC protocol is the main compatibility boundary. Missing reset command is tolerated only for `-ENOPROTOOPT`, while other command failures abort probe. I2S RX rejects rates and formats outside a narrow set. Shared-memory mapping assumes EC-reported lengths and types are coherent with the DT EC memory window or reserved AP memory; insufficient AP SHM causes WoV setup failure.

WoV buffer movement is concurrency-sensitive. The driver uses `wov_dma_lock`, but queue overflow can still drop data and logs `overrun detected`. `wov_pcm_hw_free()` drains any queued bytes into the PCM buffer before clearing `wov_substream`; that depends on runtime state still being valid. The hotword model path subtracts the TLV header size from an unsigned length after advancing the user pointer, so callers must provide a valid bytes TLV payload. EC RAM access uses `memcpy_fromio()`/`memcpy_toio()` based on the shared-memory type flag.

## Test and Build Signals

Build coverage requires Chrome EC support, ASoC, OF or ACPI platform matching, SHA-256 crypto, and PCM helpers. Probe signals include a successful capabilities command, optional debug logs for EC/AP shared-memory ranges, and tolerating or completing I2S reset. Runtime tests should cover DMIC gain get/set, I2S capture at 48 kHz with 16-bit and 24-bit samples, BCLK ratio programming, DAPM enable/disable EC commands, WoV switch toggling, hotword model upload with and without shared memory, EC WoV host event delivery, and PCM period advancement without queue overruns.
