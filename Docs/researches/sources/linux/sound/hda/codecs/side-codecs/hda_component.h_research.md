# Research: sources/linux/sound/hda/codecs/side-codecs/hda_component.h

## Purpose

`hda_component.h` declares the HDA side-codec component-binding interface shared by HDA codec masters and amplifier component drivers. It defines the fixed component slot model, callback hooks, ACPI notification support, and manager APIs implemented in `hda_component.c`.

## Important APIs and Data Structures

- `HDA_MAX_COMPONENTS` is `4`; `HDA_MAX_NAME_SIZE` is `50`.
- `struct hda_component` stores the side-codec device, display name, ACPI device, ACPI notification support/callback, and pre/main/post playback hooks.
- `struct hda_component_parent` stores a mutex, parent `struct hda_codec *`, and the fixed component array.
- ACPI notification functions are declared when `CONFIG_ACPI` is enabled and stubbed otherwise.
- Manager APIs include `hda_component_manager_playback_hook()`, `hda_component_manager_init()`, `hda_component_manager_free()`, and `hda_component_manager_bind()`.
- `hda_component_from_index()` validates an index and returns a component slot.
- `hda_component_manager_unbind()` locks the parent and calls `component_unbind_all()`.

## Control Flow

The header contributes inline flow for safe slot lookup and manager unbind. Lookup returns `NULL` for a missing parent or an out-of-range index. Unbind serializes with the parent mutex before unbinding all side-codec components from the HDA codec master.

## Dependencies

It depends on Linux ACPI, component framework, mutexes, and HDA codec definitions. The inline unbind helper also assumes `hda_codec_dev()` is available through the HDA codec headers.

## Integration Points

CS35L56 and TAS2781 bind callbacks use `hda_component_from_index()` to claim component slots and install playback hooks. HDA codec drivers use `struct hda_component_parent` to aggregate side codecs and dispatch PCM events. ACPI-aware components can mark notification support and receive forwarded events.

## Risks

The fixed four-component array must match all users' maximum amp counts. Component callbacks are plain function pointers, so bind/unbind paths must clear them consistently to avoid stale calls. The non-ACPI stubs deliberately make notification setup a no-op, so code relying on notifications must tolerate builds without ACPI support.

## Test and Build Signals

Build signals include successful inclusion by both HDA codec and side-codec drivers under ACPI and non-ACPI configurations. Runtime signals include valid index lookup, clean unbind under the parent mutex, playback hooks called only for populated slots, and no stale callback access after unbind.
