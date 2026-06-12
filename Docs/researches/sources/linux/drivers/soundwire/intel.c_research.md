# Research: sources/linux/drivers/soundwire/intel.c

## Purpose
`intel.c` implements the older Intel SoundWire manager hardware operations, exported as `sdw_intel_cnl_hw_ops`. It drives the legacy SHIM/ALH register block, exposes optional debugfs views, powers links up and down, synchronizes multi-link bank switches, registers ASoC DAIs, and maps PCM streams onto Cadence PDI resources.

## Important APIs and Data Structures
- `sdw_intel_cnl_hw_ops` is the file's integration object. It supplies debugfs, DAI registration, bus lifecycle, link power, wake, bank-switch, and sync callbacks consumed through the wrappers in `intel.h`.
- `struct sdw_intel`, `struct sdw_cdns`, `struct sdw_cdns_stream_config`, `struct sdw_cdns_pdi`, and `struct sdw_cdns_dai_runtime` are the central runtime structures.
- `intel_link_power_up()` and `intel_link_power_down()` manipulate shared SHIM link power state using `link_res->shim_lock` and `link_res->shim_mask`.
- `intel_hw_params()`, `intel_prepare()`, `intel_hw_free()`, `intel_trigger()`, and `intel_pcm_set_sdw_stream()` form the ASoC DAI callback surface.
- `intel_pdi_init()`, `intel_pdi_get_ch_cap()`, `intel_pdi_shim_configure()`, and `intel_pdi_alh_configure()` translate SHIM PDI capabilities into Cadence and ALH stream programming.

## Control Flow
The link startup path is indirect: the auxiliary link driver calls wrappers in `intel.h`, which call `intel_link_power_up()`, `intel_register_dai()`, and bus functions from `intel_bus_common.c`. During power-up, the code selects a clock source and synchronization period from firmware-provided `mclk_freq`, powers all enabled links on the first active link, waits for CPA/SYNCCPU bits, marks this link in `shim_mask`, and initializes the link-specific IO control registers.

For a PCM open, ASoC calls `intel_hw_params()`. The callback selects direction and channel count from ALSA parameters, allocates a Cadence PDI, programs SHIM and ALH stream registers, informs the parent DSP via `link_res->ops->params_stream`, builds an `sdw_stream_config` plus a single master port config, and adds the master to the common SoundWire stream runtime. `intel_prepare()` replays SHIM/ALH/Cadence setup after suspend. `intel_hw_free()` removes the master runtime and calls the parent `free_stream` callback.

Multi-link switching is coordinated by `intel_shim_sync_arm()`, `intel_shim_sync_go_unlocked()`, and `intel_check_cmdsync_unlocked()`. The common stream code arms each link before deferred bank-switch messages and relies on one post-bank-switch callback to issue `SYNCGO`.

## Dependencies
This file depends on the Cadence master helper layer for PDI allocation, bus programming, IRQ handling, and DAI runtime storage. It uses Linux MMIO helpers, debugfs, runtime PM, ASoC DAI/component APIs, SoundWire registers, and Intel platform callbacks in `struct sdw_intel_ops`. Hardware register definitions come from `linux/soundwire/sdw_registers.h` and Intel-specific resource definitions in `intel.h`.

## Integration Points
- Exported `sdw_intel_cnl_hw_ops` is selected by the parent Intel SoundWire resource provider.
- `intel_auxdevice.c` invokes the callbacks through the `SDW_INTEL_OPS()` wrappers.
- `stream.c` calls the bus and port operations indirectly when streams are prepared, enabled, disabled, or deprepared.
- Parent audio/DSP drivers receive stream allocation details through `params_stream` and `free_stream`.
- Debugfs entries under the bus debugfs root expose SHIM/ALH registers and writable master/slave data mode overrides.

## Risks
- Shared SHIM state is global across links; missing or mismatched `shim_lock` use would cause power and sync races.
- `intel_pdi_get_ch_cap()` hard-codes PDI 2 to eight channels, so new hardware with different reporting could be misconfigured.
- `intel_hw_params()` returns immediately if `intel_params_stream()` fails after a PDI was allocated and configured; callers rely on later cleanup through normal ALSA teardown.
- Debugfs data-mode writes taint the kernel and can desynchronize software assumptions from hardware state.
- Clock-source selection depends on `mclk_freq` divisibility and MLCS capability; bad firmware values fail link power-up.

## Test and Build Signals
Build coverage requires `CONFIG_SOUNDWIRE_INTEL`-style Intel SoundWire support plus ASoC, Cadence SoundWire, and optional `CONFIG_DEBUG_FS`. Runtime signals include successful link power-up messages, DAI registration, `sdw_stream_add_master()` success during PCM `hw_params`, and no `CONFIG_UPDATE`, CPA, or SYNCCPU timeout errors. Useful negative tests include invalid clock firmware data, multi-link bank switches, suspend/resume with active streams, and debugfs register reads.
