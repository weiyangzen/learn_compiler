# Research: sources/linux/sound/soc/intel/avs/pcm.c

## Purpose
`pcm.c` implements the AVS ASoC PCM platform/component layer. It registers FE, HDA BE, non-HDA BE, DMIC, I2S, HDA codec, and probe-adjacent components; maps ALSA DAI callbacks to AVS path operations; manages HDA host/link streams; applies hardware constraints; and rebuilds paths across suspend/resume.

## Important APIs/data structures
- `struct avs_dma_data` is the per-substream runtime state: topology path template, live path, `avs_dev`, host/link HDA stream, constraints, period work, link pointer, and substream pointer.
- FE ops are exported as `const struct snd_soc_dai_ops avs_dai_fe_ops`.
- Registration APIs include `avs_register_component()`, `avs_register_dmic_component()`, `avs_register_i2s_component()`, and `avs_register_hda_component()`.
- Component drivers are `avs_component_driver` for generic AVS PCM and `avs_hda_component_driver` for HDA-backed PCM.
- DAI ops cover non-HDA BE, HDA BE, I2S-over-HDA BE, DMIC-over-HDA BE, and FE flows.

## Control flow
- Startup finds the topology path template through DAPM edges, allocates `avs_dma_data`, stores it as DAI DMA data, tracks low-power paths, initializes period work, and applies constraints derived from `path.c`.
- FE startup additionally assigns an HDA host stream and sets PCM sync; HDA BE startup assigns an HDA link stream and records the codec or alternate HDA link.
- `hw_params` creates a live AVS path using FE and BE hardware params. FE `hw_params` also binds FE-to-BE paths after creation.
- Prepare resets and pauses the path, and HDA BE prepare programs link stream format, decouples/resets/setup stream hardware, and sets stream IDs for playback.
- Trigger callbacks start/stop HDA streams as needed and run, pause, or reset AVS paths for START/STOP/PAUSE/SUSPEND/RESUME.
- FE `hw_free` unbinds FE-to-BE, clears host stream state, and frees the path; BE `hw_free` frees the BE path and clears link mapping.
- Component suspend frees FE paths before BE paths; resume recreates BE paths before FE paths and prepares BE before FE.
- Component probe loads topology and libraries, registers components in `adev->comp_list`, and exposes a debugfs topology-name file.

## Dependencies
- Uses ALSA ASoC component/DAI/DPCM APIs, HDA core/extended stream APIs, PCM params, debugfs, `path.h`, `topology.h`, `pcm.h`, `utils.h`, and HDA codec helpers.
- Relies on firmware/topology work from `path.c` and topology parsing from `topology.c`.
- Depends on platform attributes such as `ALTHDA` to choose HDA-backed or non-HDA BE ops.

## Integration points
- `topology.c` assigns FE ops during topology DAI load and stores path templates on DAPM widgets that startup later discovers.
- `path.c` owns DSP path creation and state transitions called by PCM callbacks.
- Machine data from `snd_soc_acpi_mach` and `avs_mach_pdata` controls component naming, HDA codec registration, and TDM-expanded I2S DAIs.
- Debugfs integration exposes the loaded topology name under the component.

## Risks
- FE/BE ordering is critical: FE bind/unbind and suspend/resume ordering must match path ownership to avoid DSP resource leaks or xruns.
- DPCM reparenting and HDA private-data sharing are subtle, especially for HDA capture where resume is disabled.
- Workqueue period notification must be drained on FE shutdown to avoid use-after-free of `avs_dma_data`.
- Hardware constraints depend on topology variants and NHLT availability; mismatched topology can block stream open or hw_params.
- The source snapshot shows repeated tokens/lines in some areas; compile validation is needed to catch transcription or merge artifacts.

## Test/build signals
- Build coverage should include HDA, alternate HDA, DMIC, I2S, and generic PCM registration paths.
- Runtime stream tests should cover FE/BE hw_params, prepare, start, pause, stop, hw_free, and DPCM reparenting.
- Suspend/resume with active FE and BE streams validates the rebuild ordering and saved HDA position restoration.
- Debugfs topology-name read and library loading logs validate component probe integration.
