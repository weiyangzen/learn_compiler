# Research: sources/linux/drivers/soundwire/intel_ace2x.c

## Purpose
`intel_ace2x.c` implements Intel ACE2.x/Lunar Lake SoundWire hardware operations exported as `sdw_intel_lnl_hw_ops`. It adapts the common Intel auxiliary driver to HDaudio multi-link EML helpers, vendor-specific SHIM2 registers, ACE2.x DAI behavior, wake handling, link counting, wake-capable device ID programming, and BPT transfers.

## Important APIs and Data Structures
- `sdw_intel_lnl_hw_ops` is the exported generation callback table.
- `intel_ace2x_bpt_send_async()` and `intel_ace2x_bpt_wait()` implement SoundWire BPT/BRA transfers through SoundWire stream setup plus HDaudio BPT DMA helpers.
- `intel_link_power_up()` and `intel_link_power_down()` use `hdac_bus_eml_sdw_*` helpers instead of directly programming legacy SHIM link-control bits.
- `intel_shim_vs_init()` programs vendor-specific ACTMCTL fields from `struct sdw_intel_prop`.
- `intel_program_sdi()` maps wake-capable SoundWire device numbers to HDaudio LSDIID state.
- DAI callbacks mirror the older Intel path but leave SHIM programming to callback functions and call parent trigger hooks.

## Control Flow
Power-up selects a synchronization period and SHIM2 clock source from `mclk_freq`, powers the link through HDaudio EML, sets the vendor clock source, initializes shared sync period and link interrupts for the first active link, marks `shim_mask`, and programs vendor-specific ACTMCTL. Power-down clears this link from `shim_mask`, disables shared SDW interrupts once the final link is down, and powers down the EML link.

PCM stream setup follows the common Intel pattern: `intel_hw_params()` allocates a Cadence PDI, computes Intel ALH stream ID, configures the Cadence stream, informs the parent DSP through `params_stream`, and adds the master to the SoundWire stream. `intel_prepare()` always re-informs the parent DSP and reconfigures Cadence on resume. `intel_trigger()` first delegates to parent trigger ops for HDaudio DMA/firmware work, then updates pause/suspend bookkeeping.

BPT flow creates a temporary `SDW_STREAM_BPT` stream, adds a DP0 slave endpoint, allocates PDI0/PDI1 master endpoints, prepares the stream, calculates per-section DMA buffer sizes and padding, opens HDaudio BPT DMA, fills TX buffers, starts DMA asynchronously, enables the SoundWire stream, waits for completion, disables the stream, checks write/read responses, and tears the temporary stream down.

## Dependencies
This file depends on HDaudio and SOF HDA multi-link APIs, HDA SoundWire BPT helpers, Cadence master helpers, ASoC DAI APIs, SoundWire stream APIs, and Intel common bus functions. It imports the `SND_SOC_SOF_HDA_MLINK` and `SND_SOC_SOF_INTEL_HDA_SDW_BPT` namespaces.

## Integration Points
- `intel_auxdevice.c` uses this ops table when the parent resource selects ACE2.x hardware.
- `intel_bus_common.c` supplies bus start/stop and bank switch sequencing reused by this generation.
- `stream.c` is used both for normal audio streams and temporary BPT streams.
- HDaudio EML helpers own low-level power, sync, LSDIID, wake, and interrupt control.
- `intel_ace2x_debugfs.c` provides this generation's debugfs callbacks.

## Risks
- BPT setup has many staged resources; any missed cleanup can leave `bus.bpt_stream`, PDI allocations, or DMA buffers live.
- `intel_ace2x_bpt_close_stream()` clears `bus.bpt_stream` but does not call `sdw_release_stream()` in the normal close path shown here, which should be checked against ownership expectations.
- BPT is mutually exclusive with regular streams through stream refcounts; error handling must preserve those counters.
- Power and sync state are shared across links through `shim_mask` and the HDaudio bus lock.
- `intel_pdi_init()` sets `pcm_out` from the ISS field, which is intentional only if ACE2.x reports symmetric in/out capability; otherwise it is a likely port-count risk.

## Test and Build Signals
Build requires the SoundWire Intel path plus reachable HDaudio multi-link and BPT helper namespaces. Runtime signals include successful `hdac_bus_eml_sdw_power_up_unlocked()`, link count validation, DAI registration, normal PCM prepare/trigger/free flows, and BPT read/write transfers of at least `INTEL_BPT_MSG_BYTE_MIN` bytes. Suspend/resume tests should verify wake IRQ masking, `params_stream` replay, and multi-link `SyncGO` completion.
