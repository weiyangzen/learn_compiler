# Research: sources/linux/sound/hda/codecs/helpers/thinkpad.c

## Purpose
Provides include-style helper fixups for Lenovo/IBM ThinkPad mute and mic-mute LED integration through the ThinkPad ACPI platform driver.

## Important APIs/Data Structures
- `is_thinkpad()` checks Lenovo subsystem vendor ID and ACPI devices `LEN0068`, `LEN0268`, or `IBM0068`.
- `hda_fixup_thinkpad_acpi()` registers generic HDA mute and mic-mute LED class devices during pre-probe.
- When `CONFIG_THINKPAD_ACPI` is disabled, the helper provides a no-op stub with the same signature.

## Control Flow
- During `HDA_FIXUP_ACT_PRE_PROBE`, the helper confirms the system is a ThinkPad by subsystem and ACPI identity.
- Matching systems register mute and micmute LED cdevs through generic HDA helper APIs.
- Other fixup action phases do nothing.

## Dependencies
- Depends on `CONFIG_THINKPAD_ACPI` for ACPI-based platform detection and LED behavior.
- Uses ACPI lookup, LED class support, and generic HDA LED helper functions from the including codec driver.

## Integration Points
- Included by Realtek codec fixup code and selected from ThinkPad-specific quirk paths.
- Connects ALSA codec mute state to ThinkPad platform LEDs.

## Risks
- ACPI ID coverage must match real ThinkPad generations; missing IDs produce no LED integration.
- Non-Lenovo subsystem IDs are rejected even if ACPI IDs exist.
- Disabled `CONFIG_THINKPAD_ACPI` builds intentionally lose runtime LED support while preserving compile coverage.

## Test/Build Signals
- Build signal: both `CONFIG_THINKPAD_ACPI=y/m` and disabled configurations compile due to real/stub function definitions.
- Runtime signals: on matching ThinkPads, mute and micmute LEDs follow HDA mute state; unrelated systems do not get LED cdevs.
