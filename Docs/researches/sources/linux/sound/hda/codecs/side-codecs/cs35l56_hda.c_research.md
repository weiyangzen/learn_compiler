# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l56_hda.c

## Purpose

`cs35l56_hda.c` is the shared HDA side-codec driver for Cirrus Logic CS35L56-family smart amplifiers. It owns playback state transitions, DSP firmware loading, ALSA controls, calibration/debugfs hooks, ACPI indexing, component binding to an HDA codec, and runtime/system power management for both I2C and SPI bus wrappers.

## Important APIs and Data Structures

- `cs35l56_hda_dai_config[]` programs ASP1 for the HDA audio link and resets firmware-applied mixer defaults.
- Playback functions include `cs35l56_hda_play()`, `cs35l56_hda_pause()`, and `cs35l56_hda_playback_hook()`.
- ALSA control handlers cover ASP TX source selection, posture number, and speaker playback volume.
- Firmware helpers include `cs35l56_hda_request_firmware_file()`, `cs35l56_hda_request_firmware_files()`, `cs35l56_hda_fw_load()`, and `cs35l56_hda_dsp_work()`.
- Calibration/debugfs paths use `cs35l56_hda_apply_calibration()` and `cs35l56_hda_cal_debugfs_fops`.
- Component callbacks `cs35l56_hda_bind()` and `cs35l56_hda_unbind()` attach the amp to an `hda_component_parent`.
- PM callbacks implement runtime suspend/resume and multi-stage system suspend/resume.
- ACPI/platform helpers include `cs35l56_hda_read_acpi()`, `cs35l56_hda_apply_platform_fixups()`, and the Yoga Book 9i fixup.
- Public functions exported through the header include `cs35l56_hda_common_probe()` and `cs35l56_hda_remove()`.

## Control Flow

Bus-specific probes allocate `struct cs35l56_hda`, initialize the transport regmap, and call `cs35l56_hda_common_probe()`. Common probe reads ACPI, determines amp index and count, derives firmware system/amp names, initializes reset handling and CS35L56 base state, configures DSP structures, writes DAI defaults, enables runtime PM, and registers as a component.

When the HDA codec component master binds, `cs35l56_hda_bind()` stores the component device, codec pointer, playback hook, queues DSP firmware work on `system_long_wq`, creates ALSA controls, and optionally creates debugfs/calibration files. Firmware work resumes the device, reads firmware protection state, locates system-specific or generic `.wmfw`/`.bin` files, powers the DSP up, applies calibration, sends mailbox reinit/playback commands, and logs tuning.

Playback prepare waits for firmware work to complete, prevents duplicate starts, resumes the device, sends `AUDIO_PLAY`, waits for firmware PS0, and enables ASP RX/TX slots. Cleanup sends `AUDIO_PAUSE`, disables ASP slots, and autosuspends. System suspend pauses playback, disables shared IRQ races, force-suspends runtime PM, and handles shared reset in late/noirq stages. Resume reverses those steps, reloads firmware if required, and restarts playback if it had been active.

## Dependencies

The file depends on ACPI, GPIO, debugfs, runtime PM, regmap, ALSA control/core APIs, HDA codec/generic PCM action constants, Cirrus `cs35l56` shared support, `cs_dsp`, firmware loading, `cs-amp-lib`, `cirrus_scodec`, and `hda_component`. It also relies on bus wrappers to provide initialized regmaps and device IDs.

## Integration Points

The key integration point is the HDA component framework: HDA codec drivers bind side codecs by index, then call playback hooks during PCM open/prepare/cleanup paths. Firmware naming integrates with `/lib/firmware/cirrus/...` conventions using chip type, revision, security state, system subsystem ID, speaker ID, and amp name. Runtime PM and mailbox commands coordinate chip power state with DSP firmware state. ALSA controls are added to the parent codec card rather than to a standalone sound card.

## Risks

DSP firmware sequencing is sensitive: playback and control access must flush `dsp_work` before touching firmware-backed registers. Firmware filename fallback order affects whether system-specific tuning is used. Shared reset and shared IRQ lines create race windows that the staged PM callbacks explicitly manage. ACPI index errors can bind an amp to the wrong component slot or firmware profile. Control removal assumes controls were created during bind; error paths must keep pointers consistent. Calibration is intentionally non-fatal, but invalid calibration leaves firmware using defaults.

## Test and Build Signals

Build signals include successful linking against `SND_SOC_CS35L56_SHARED`, `SND_HDA_SCODEC_COMPONENT`, `cs_dsp`, HDA codec, and optional debugfs/calibration configs. Runtime signals include ACPI index discovery, component bind/unbind success, DSP firmware work completing, ALSA controls appearing with amp-specific names, playback hooks sending mailbox play/pause, runtime autosuspend/resume succeeding, firmware reload after suspend when needed, and no IRQ/reset races across system suspend/resume.
