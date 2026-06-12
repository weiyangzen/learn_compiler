# Research: sources/linux/sound/soc/sof/intel/hda-mlink.c

## Purpose
This file implements SOF's HDaudio multi-link and extended multi-link management. It enumerates regular HDA and alternate links, exposes exported helpers for SoundWire/SSP/DMIC/UAOL link capabilities, powers sublinks up and down with reference counting, manages link synchronization, maps SoundWire streams to channel windows, and handles SoundWire microphone privacy state.

## Important APIs and Data Structures
- `struct hdac_ext2_link` wraps `struct hdac_ext_link` with alternate-link metadata, sublink count, link ID/version, per-link `eml_lock`, per-sublink refcounts, calculated SHIM/IP/VS register bases, and `mic_privacy_mask`.
- `hda_bus_ml_init()` and `hda_bus_ml_free()` allocate and release `hdac_ext2_link` objects from the ML capability table.
- `hdac_bus_eml_*()` exports count, interrupt, sync, power, offload, LSDIID, stream/channel map, mutex, and privacy helpers under `SND_SOC_SOF_HDA_MLINK`.
- SoundWire shortcuts such as `hdac_bus_eml_sdw_power_up_unlocked()`, `hdac_bus_eml_sdw_map_stream_ch()`, and `hdac_bus_eml_sdw_get_hlink()` specialize the generic EML helpers for `AZX_REG_ML_LEPTR_ID_SDW`.

## Control Flow
Initialization starts with `hda_bus_ml_init()`, reads the ML link count, and calls `hda_ml_alloc_h2link()` for each link. `hdaml_lnk_enum()` decodes `LCAP` and `LEPTR`; regular HDA links initialize `lsdiid` and a default refcount, while alternate links calculate per-IP register offsets based on the link ID.

Runtime users locate a link through `find_ext2_link()`. Power helpers increment either the regular-link refcount or the alternate sublink refcount, program SPA, poll CPA, and enable mic privacy change interrupts when applicable. Power-down reverses the refcount and disables privacy interrupts before clearing SPA. Sync helpers manipulate `LSYNC` to program period, arm sublinks, issue `SYNCGO`, and test command-sync state. SoundWire channel mapping writes `PCMSyCM` with low/high channel, stream ID, and direction fields.

## Dependencies
The file depends on HDaudio register definitions from `<sound/hda_register.h>`, HDaudio extended-bus types from `<sound/hdaudio_ext.h>`, and the public multi-link API from `<sound/hda-mlink.h>`. It also relies on Linux bitfield helpers, `readl`/`writel` MMIO accessors, `scoped_guard(mutex, ...)`, and `snd_hdac_ext_bus_link_*()` for legacy regular-link power transitions.

## Integration Points
The exported namespace is consumed by SOF HDA generic code, SoundWire BPT helpers, and newer platform code such as Lunar Lake. `hda.c` obtains the EML mutex and SoundWire link information during SoundWire probe. `hda-sdw-bpt.c` uses the SoundWire hlink and stream/channel mapping. `lnl.c` enables SSP/DMIC offload via `hdac_bus_eml_enable_offload()`. Microphone privacy checks are invoked through platform descriptor callbacks.

## Risks
The file directly sequences hardware state transitions, so refcount imbalance or missing lock coverage can leave links powered unexpectedly or corrupt shared `LCTL`/`LSYNC` fields. Some helpers intentionally expose unlocked variants; callers must already hold the relevant lock or operate during serialized setup. The code includes duplicated statements in `hdaml_link_enable_interrupt()` and `hdac_bus_eml_sdw_sync_arm_unlocked()`, which are harmless-looking but maintenance risks. Bounds checks rely on `sublink >= slcount`; mask validation in `hdac_bus_eml_set_mic_privacy_mask()` should remain aligned with zero-based sublink numbering.

## Test and Build Signals
Compile coverage requires `CONFIG_SND_SOC_SOF_HDA_MLINK`. Build failures would surface as missing `AZX_REG_ML_*` definitions, namespace import issues, or syntax errors in exported helpers. Runtime signals include link enumeration debug logs, `-EINVAL` on unsupported alternate link IDs or invalid sublinks, `-EIO`/`-EAGAIN` from poll timeouts, and mic privacy debug messages when privacy status is active.
