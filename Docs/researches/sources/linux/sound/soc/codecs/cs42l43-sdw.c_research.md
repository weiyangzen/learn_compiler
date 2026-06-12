# Research: sources/linux/sound/soc/codecs/cs42l43-sdw.c

## Purpose

`cs42l43-sdw.c` provides small SoundWire stream helper functions for the CS42L43 codec driver. It does not register a SoundWire slave driver itself; instead it exports helper APIs consumed by the main CS42L43 ASoC codec DAI implementation when SoundWire support is enabled.

## Important APIs and Data Structures

- `cs42l43_sdw_add_peripheral()` converts ALSA PCM parameters to SoundWire stream/port configs and adds the CS42L43 SoundWire slave to a stream.
- `cs42l43_sdw_remove_peripheral()` removes the slave from the SoundWire stream.
- `cs42l43_sdw_set_stream()` stores the SoundWire stream pointer in the DAI DMA-data slot.
- All three helpers are exported in the `SND_SOC_CS42L43` namespace.

## Control Flow

During `hw_params()` in the main codec DAI path, the CS42L43 code can call `cs42l43_sdw_add_peripheral()`. The helper fetches `struct cs42l43_codec` from the component, obtains the `sdw_stream_runtime` previously attached to the DAI, resolves the parent device as an `sdw_slave`, converts PCM params via `snd_sdw_params_to_config()`, sets the SoundWire port number to `dai->id`, and calls `sdw_stream_add_slave()`.

During stream teardown, `cs42l43_sdw_remove_peripheral()` retrieves the same DAI DMA-data stream and calls `sdw_stream_remove_slave()`. `cs42l43_sdw_set_stream()` is the ASoC DAI callback that records the stream pointer for the correct playback or capture direction.

## Dependencies

The file depends on the SoundWire core, ASoC DAI/component APIs, ALSA PCM params, and `struct cs42l43_codec` from `cs42l43.h`. It assumes the codec device's parent is the SoundWire slave device.

## Integration Points

- Declarations and stubs are in `cs42l43.h`; callers can compile when `CONFIG_SND_SOC_CS42L43_SDW` is disabled, receiving `-EINVAL` or NULL callbacks.
- Main codec DAI operations in `cs42l43.c` use these helpers for SoundWire DAIs and rely on `snd_soc_dai_dma_data_set()` to bridge ASoC link setup to SoundWire stream runtime.
- SoundWire port selection is tied to `dai->id`, so the DAI table in `cs42l43.c` must use IDs matching the SoundWire data-port numbers.

## Risks

- Missing `sdw_stream_runtime` returns `-EINVAL`; machine/link setup must call the DAI `set_stream` path before `hw_params()`.
- Incorrect DAI IDs will configure the wrong SoundWire port.
- The parent-device assumption must hold for all CS42L43 SoundWire instantiations.
- This module exports helpers but no driver entry point, so namespace/import and Kconfig dependencies must keep it linked with the main codec user.

## Test and Build Signals

- Build with `CONFIG_SND_SOC_CS42L43_SDW` enabled to validate exported helper linkage and with it disabled to validate stubs in `cs42l43.h`.
- Runtime SoundWire tests should verify stream add/remove for each SoundWire DAI port and confirm failures are logged as "Failed to add sdw stream" when the core rejects a configuration.
- ASoC link tests should ensure `set_stream` is called before `hw_params()`.
