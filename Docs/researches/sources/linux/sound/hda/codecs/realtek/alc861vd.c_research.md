# Research: sources/linux/sound/hda/codecs/realtek/alc861vd.c

## Purpose
This file implements the Realtek ALC861-VD and ALC660-VD HDA codec driver. It is a small Realtek-family driver based on the ALC882-style topology but with ALC861-VD pin parsing and a few board fixups for GPIO reset and pin capability correction.

## Important APIs/Data Structures
The main routines are `alc861vd_parse_auto_config()`, `alc861vd_probe()`, `alc861vd_fixup_dallas()`, and `alc660vd_fixup_asus_gpio1()`. Important tables are `alc861vd_fixups[]`, `alc861vd_fixup_tbl[]`, `alc861vd_codec_ops`, and `snd_hda_id_alc861vd[]`. The local fixups cover Dallas/HP/Toshiba pin capability overrides and ASUS GPIO1 setup.

## Control Flow
Probe allocates the Realtek spec with mixer NID `0x0b`, sets optional beep NID `0x23`, installs `alc_eapd_shutup`, runs pre-init, selects PCI fixups, and applies pre-probe fixups. The auto parser ignores NID `0x1d` and uses SSID pins `0x15`, `0x1b`, and `0x14`. If analog routing exists, the beep amp is configured on NID `0x0b`, input index `0x05`. Probe then applies post-probe fixups and hands later lifecycle stages to common Realtek/generic operations.

## Dependencies
The file depends on `realtek.h`, shared Realtek allocation, EAPD, beep, GPIO, and auto-parser helpers, plus HDA fixup and pin capability override APIs. The Dallas fixup calls `snd_hda_override_pin_caps()` to exclude VREF80 behavior from pins `0x18` and `0x19`.

## Integration Points
The module registers HDA IDs `0x10ec0660` and `0x10ec0862`. Its codec ops integrate with ALSA mixer, PCM, jack, suspend/resume, power-status, and stream-PM paths through the common Realtek implementation. The ASUS GPIO fixup chains into the shared `alc_fixup_gpio()` logic while also ensuring GPIO1 is in the spec mask.

## Risks
Pin capability overrides are hardware-specific; applying the Dallas fixup to the wrong board can remove valid VREF modes from mic pins. GPIO1 reset affects amplifier or board logic and must remain tightly matched. As with other small Realtek drivers, the generic auto-parser carries most topology decisions, so bad BIOS pin defaults may still need explicit quirks.

## Test/Build Signals
Build signals are successful compilation and HDA device table export. Runtime signals include matching ALC660-VD/ALC861-VD IDs, correct quirk application on HP TX1000, ASUS A7-K, and Toshiba L30-149, successful auto parser output, beep mixer creation where applicable, jack events, and clean suspend/resume with EAPD shutup.
