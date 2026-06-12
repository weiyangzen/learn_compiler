# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda.c

## Purpose
This file implements the shared HDA side-codec support for Cirrus Logic CS35L41 smart amplifiers. It handles ACPI/property parsing, register/OTP initialization, firmware and tuning selection, DSP lifecycle, calibration, playback hooks, runtime/system power management, component binding to the HDA codec, interrupt setup, controls, and exported probe/remove/PM entry points used by bus frontends.

## Important APIs/Data Structures
Public APIs are `cs35l41_hda_probe()`, `cs35l41_hda_remove()`, `cs35l41_get_speaker_id()`, `cs35l41_hda_parse_acpi()`, and exported `cs35l41_hda_pm_ops`. Key internal structures include tuning parameter headers, firmware ID tables, register sequences for HDA config/mute/unmute, `struct cs35l41_hda` from the header, `cs35l41_irq` tables, and `component_ops`. Important internal routines include firmware request helpers, `cs35l41_init_dsp()`, `cs35l41_smart_amp()`, playback hook functions, `cs35l41_hda_bind()`, `cs35l41_hda_apply_properties()`, ACPI mute notification handling, runtime/system suspend/resume callbacks, and mixer control creation.

## Control Flow
Probe allocates `struct cs35l41_hda`, reads ACPI and optional extra DSD properties, toggles reset, performs software reset, waits for OTP boot, verifies device/revision IDs, applies errata and OTP unpacking, reads calibration, mutes the amplifier, initializes firmware work and runtime PM, applies boost/GPIO/channel properties, and registers as a component. Bind connects the side-codec to the HDA component parent, records the HDA codec/card, derives an SSID when needed, optionally autostarts speaker-protection firmware, creates ALSA card controls, installs playback hooks, registers ACPI notification behavior, and links the side-codec device to the HDA codec device. Playback open/resume paths runtime-resume the amp, load/update mixer state, enable AMP and DSP monitoring, unmute after global enable, pause/mute on cleanup, and optionally schedule deferred firmware loading on close.

## Dependencies
The file depends on ACPI, EFI, firmware loading, regmap, regmap IRQ, runtime PM, SPI metadata, ALSA HDA/generic/component helpers, ASoC CS35L41 library functions, Cirrus DSP firmware APIs, Cirrus amp calibration library, GPIO descriptors, workqueues, mutex guards, and property helpers from `cs35l41_hda_property.h`.

## Integration Points
Bus-specific I2C/SPI drivers call `cs35l41_hda_probe()` and `cs35l41_hda_remove()` and share `cs35l41_hda_pm_ops`. HDA codec drivers consume the side-codec through the HDA component framework and playback hooks in `struct hda_component`. Firmware files are requested from `cirrus/cs35l41-*.wmfw` and `.bin`, with names based on DSP name, firmware type, ACPI subsystem ID, speaker ID, and amplifier name. ALSA card controls expose firmware type, firmware load, and forced mute state.

## Risks
Firmware selection has many fallback paths; wrong SSID, speaker ID, amp name, or filename normalization can load generic tuning or no tuning. Playback, firmware work, and PM transitions share `fw_mutex`; ordering bugs can load/unload firmware during active playback. External boost modes have suspend limitations, and interrupt setup failures leave amp faults less recoverable. ACPI property parsing and GPIO indexing must match platform firmware exactly. Calibration data is optional but device-specific; applying the wrong data would affect speaker protection.

## Test/Build Signals
Build signals include successful linking with CS35L41 ASoC, CS DSP, firmware, regmap IRQ, and HDA component dependencies. Runtime signals include probe logs with device revision, successful ACPI property parsing, component binding, firmware load or intentional bypass, ALSA controls creation, playback hook activity, mute/unmute register writes, runtime suspend/resume, ACPI mute notifications, IRQ handler registration, and absence of OTP/ID/regcache errors.
