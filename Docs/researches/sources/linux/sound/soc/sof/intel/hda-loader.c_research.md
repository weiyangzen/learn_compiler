# Research: sources/linux/sound/soc/sof/intel/hda-loader.c

## Purpose
This file implements the generic HDA code-loader firmware path for cAVS/ACE SOF platforms. It prepares HDA streams for DMA firmware transfer, initializes DSP ROM boot, supports IMR restore boot, loads base firmware and IPC4 libraries, handles ICCMAX boot, and parses Intel cAVS extended manifest data.

## Important APIs/Data Structures
Exports include `hda_cl_prepare`, `cl_dsp_init`, `hda_cl_trigger`, `hda_cl_cleanup`, `hda_dsp_cl_boot_firmware_iccmax`, `hda_dsp_cl_boot_firmware`, `hda_dsp_ipc4_load_library`, and `hda_dsp_ext_man_get_cavs_config_data`. Important state is stored in `struct sof_intel_hda_dev`: code-loader DMA buffers, IMR boot flags, boot iteration, delayed boot behavior, clock config, and library/basefw buffer markers.

## Control Flow
Cold boot prepares a playback code-loader stream, copies the firmware payload into a persistent or temporary DMA buffer, retries ROM init up to `HDA_FW_BOOT_ATTEMPTS`, processes pending SoundWire wake events after ROM init, starts DMA, waits for firmware-entered status, and cleans up the stream. IMR boot skips DMA when supported and successful. IPC4 library loading prepares DMA, optionally sends LOAD_LIBRARY_PREPARE, starts DMA, sends LOAD_LIBRARY, stops DMA, and cleans up. Extended manifest parsing iterates token/value pairs and records cAVS LPRO clock config.

## Dependencies
The file depends on generic HDA data stream helpers, HDA DSP core and IPC interrupt helpers, SOF firmware metadata, IPC4 firmware library structures, cAVS extended manifest definitions, SoundWire wake processing, and chip descriptor callbacks such as `cl_init`.

## Integration Points
HDA common ops use this file for firmware run and platform extended manifest parsing. APL and CNL operation initialization use the generic boot path and IPC4 library loading hook. ICCMAX boot wraps the normal boot path with a capture stream and guardband preservation.

## Risks
Persistent code-loader buffers improve boot speed but require careful invalidation when library payloads replace base firmware. IMR restore failures fall back to cold boot and set state flags that affect future boots. Firmware size must exceed payload offset. Cleanup errors can replace a successful boot result. Library loading relies on firmware support for optional prepare messages.

## Test/Build Signals
Runtime signals include successful ROM init within retry limits, firmware-entered status after DMA, IMR boot success or clean fallback, basefw buffer reuse, IPC4 library load success including older firmware `-EOPNOTSUPP` prepare fallback, and manifest parsing logs for LPRO/HPRO.
