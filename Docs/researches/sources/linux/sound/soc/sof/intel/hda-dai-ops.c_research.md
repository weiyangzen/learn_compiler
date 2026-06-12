# Research: sources/linux/sound/soc/sof/intel/hda-dai-ops.c

## Purpose
This file selects and implements widget-level DMA operations for HDA, SSP, DMIC, SoundWire/ALH, chain-DMA, and DSP-less DAI paths on HDA SOF platforms. It abstracts link stream assignment, stream formatting, link lookup, trigger sequencing, and IPC-specific pipeline handling.

## Important APIs/Data Structures
The main exported API is `hda_select_dai_widget_ops()`, which returns a `struct hda_dai_widget_dma_ops`. Static operation tables include IPC4 HDA/SSP/DMIC/SDW ops, IPC4 chain-DMA ops, IPC3 HDA ops, and DSP-less HDA/SDW ops. Key helpers include `hda_link_stream_assign`, `hda_assign_hext_stream`, `hda_release_hext_stream`, `hda_trigger`, `hda_ipc4_pre_trigger`, `hda_ipc4_post_trigger`, and stream-format calculators.

## Control Flow
For HDA link builds, selection first handles DSP-less mode, then chooses by IPC type and DAI type. IPC3 supports HDA DAI ops. IPC4 supports HDA, SSP, DMIC, and ALH on ACE 2.0 or newer for non-HDA DAIs, and selects chain-DMA variants when the pipeline requests it. Trigger flow may pause a pipeline before stopping hardware, start or clear link DMA, then move IPC4 pipeline state to running or reset state counters after stop.

## Dependencies
The file depends on ASoC DPCM runtime data, HDA extended streams and links, SOF IPC4 topology structures, DAI private data, HDA mlink helpers, and SOF IPC topology DAI configuration.

## Integration Points
`hda-dai.c` calls the selected ops during DAI hw_params, trigger, prepare, and cleanup. Generation-specific ops initialization calls `hda_set_dai_drv_ops()` to attach DAI-level operation callbacks that eventually use these widget DMA operations.

## Risks
Stream assignment depends on decoupled host/link DMA state and on quirks such as `SOF_INTEL_PROCEN_FMT_QUIRK`. Incorrect pipeline state transitions can deadlock IPC4 pause/start handling. DSP-less mode intentionally supports only selected DAI types. Non-HDA DAI ops are gated by ACE 2.0 hardware version; using them earlier returns NULL.

## Test/Build Signals
Build coverage depends on `CONFIG_SND_SOC_SOF_HDA_LINK`. Runtime signals include successful link stream assignment, proper stream ID programming for playback, correct format values for HDA/DMIC/generic streams, IPC4 pipeline state transitions, and clean resource release on hw_free.
