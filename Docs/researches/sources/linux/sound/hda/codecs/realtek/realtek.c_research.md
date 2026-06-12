# Research: sources/linux/sound/hda/codecs/realtek/realtek.c

## Purpose
This file is the shared helper implementation for Realtek HDA codec drivers. It centralizes coefficient access, GPIO setup, EAPD and PLL initialization, SKU/subsystem parsing, generic parser glue, codec allocation, beep controls, headset mode state machines, LED hooks, dual-codec behavior, suspend/resume, and exported fixup helpers used by many Realtek codec modules.

## Important APIs/Data Structures
Exported APIs include `alc_read_coefex_idx()`, `alc_write_coefex_idx()`, `alc_update_coefex_idx()`, `alc_get_coef0()`, `alc_process_coef_fw()`, `alc_setup_gpio()`, `alc_update_gpio_data()`, `alc_fix_pll_init()`, `alc_fill_eapd_coef()`, `alc_auto_setup_eapd()`, `alc_auto_parse_customize_define()`, `alc_subsystem_id()`, `alc_build_controls()`, `alc_init()`, `alc_suspend()`, `alc_resume()`, `alc_parse_auto_config()`, `alc_alloc_spec()`, and many common fixups. Key local structures include codec rename tables, coefficient firmware arrays, beep mixer descriptors, headset coefficient sequences, and channel-map tables.

## Control Flow
Codec drivers call `alc_alloc_spec()` during probe to allocate and initialize `struct alc_spec`, set generic parser defaults, initialize the coefficient mutex, and rename codecs from presets. Driver-specific probe code then calls `alc_pre_init()`, fixups, and `alc_parse_auto_config()`, which parses BIOS pin defaults, optionally checks SSID routing, and invokes the generic HDA auto parser. At init time `alc_init()` reruns pre-init on hibernation restore, invokes optional codec init hooks, initializes the generic parser, applies PLL and amp setup, applies queued verbs, and runs init-phase fixups. Suspend calls `alc_shutup()` and optional power hooks; resume delays for depop unless disabled, reinitializes the codec and regmap, and checks power status.

## Dependencies
The file depends on `realtek.h`, ALSA HDA codec APIs, generic parser helpers, jack and beep support, Linux mutex cleanup guards, LED classdev hooks through generic HDA helpers, and side-codec component namespace imports. Hardware access is primarily through HDA verbs, coefficient index/proc-coef verbs, GPIO verbs, pin control verbs, and regmap synchronization.

## Integration Points
All Realtek per-codec drivers in this folder import the `SND_HDA_CODEC_REALTEK` namespace and use this file for common probe, build, init, suspend/resume, jack, and fixup behavior. It also touches user-space integration by renaming codec/card controls for UCM profiles and by adding mute/micmute LED class devices. Component integration is present through `hda_component_parent` in `struct alc_spec` and the module imports `SND_HDA_SCODEC_COMPONENT`.

## Risks
Coefficient access must be serialized and power-managed; bypassing the mutex or PM wrappers can corrupt vendor coefficient state. The headset mode code is timing-sensitive, contains many codec-ID-specific coefficient sequences, and uses sleeps during detection. SKU parsing and subsystem-ID handling infer board routing from packed bitfields, so checksum or override mistakes can change GPIO and headphone routing. Common fixups are shared across many drivers; changing one can regress multiple codec families.

## Test/Build Signals
Build signals include exported symbol resolution for all Realtek codec modules and optional beep/LED/component configurations. Runtime signals include successful Realtek codec allocation, parser output, expected control/PCM generation, coefficient reads/writes without errors, GPIO and LED behavior, headset type detection, EAPD power transitions, suspend/resume without pops, and stable behavior on dual-codec systems.
