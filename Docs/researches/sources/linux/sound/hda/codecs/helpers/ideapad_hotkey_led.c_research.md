# Research: sources/linux/sound/hda/codecs/helpers/ideapad_hotkey_led.c

## Purpose
Provides include-style helper fixups for Lenovo Ideapad mute and mic-mute LED integration through the ideapad ACPI platform driver.

## Important APIs/Data Structures
- `is_ideapad()` checks the Lenovo subsystem vendor ID and ACPI device presence for `LHK2019` or `VPC2004`.
- `hda_fixup_ideapad_acpi()` adds generic HDA mute and mic-mute LED class devices during pre-probe.
- When `CONFIG_IDEAPAD_LAPTOP` is disabled, the same fixup function is a no-op stub.

## Control Flow
- During `HDA_FIXUP_ACT_PRE_PROBE`, the helper verifies the machine is an Ideapad using subsystem and ACPI checks.
- If matched, it registers mute and micmute LED cdev hooks with `snd_hda_gen_add_mute_led_cdev()` and `snd_hda_gen_add_micmute_led_cdev()`.
- Other fixup action phases do nothing.

## Dependencies
- Depends on `CONFIG_IDEAPAD_LAPTOP` for real ACPI probing and LED integration.
- Uses ACPI device lookup, Linux LED class support, and generic HDA LED helper APIs from the including codec driver.

## Integration Points
- Intended to be included by Realtek codec fixup code and referenced from model/quirk fixups.
- Bridges HDA mute state to Ideapad platform hotkey LEDs.

## Risks
- ACPI HID matching must stay aligned with Ideapad platform-driver support.
- Only subsystem vendor high word `0x17aa` is checked; incorrect subsystem IDs can suppress LED support.
- With `CONFIG_IDEAPAD_LAPTOP` disabled, the helper silently compiles to no-op behavior.

## Test/Build Signals
- Build signal: both enabled and disabled `CONFIG_IDEAPAD_LAPTOP` configurations compile because a real function or stub is provided.
- Runtime signals: on matching Ideapads, ALSA mute and micmute changes drive the platform LEDs; non-Ideapad systems remain unaffected.
