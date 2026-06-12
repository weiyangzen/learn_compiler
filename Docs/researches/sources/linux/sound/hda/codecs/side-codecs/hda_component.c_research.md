# Research: sources/linux/sound/hda/codecs/side-codecs/hda_component.c

## Purpose

`hda_component.c` implements a small exported component-binding library for HDA side codecs. It lets an HDA codec driver act as a component master, match amplifier devices by bus/HID/index-derived names, bind them into fixed component slots, dispatch playback hooks, and optionally route ACPI notifications.

## Important APIs and Data Structures

- `hda_component_manager_init()` initializes a `struct hda_component_parent`, builds component matches, and registers the component master.
- `hda_component_manager_bind()` clears component slots and calls `component_bind_all()`.
- `hda_component_manager_free()` unregisters the component master.
- `hda_component_manager_playback_hook()` invokes pre, main, and post playback hooks for every bound component.
- ACPI helpers include `hda_component_acpi_device_notify()`, `hda_component_manager_bind_acpi_notifications()`, and `hda_component_manager_unbind_acpi_notifications()`.
- `struct hda_scodec_match` carries bus name, HID, match string, and index for matching side-codec devices.
- `hda_comp_match_dev_name()` performs relaxed device-name matching.

## Control Flow

Initialization stores the parent codec, initializes the mutex, allocates one match descriptor per expected side codec, and registers a component master with those matches. Matching checks that a device name starts with the requested bus prefix, optionally skips a one-digit bus number, formats the expected HID/index suffix, and requires exact suffix equality. Binding zeroes component slots, locks the parent, and binds all matched components. Side-codec bind callbacks then populate individual `struct hda_component` entries.

Playback dispatch runs under the parent mutex in three passes: all pre-hooks, all main hooks, then all post-hooks. ACPI notification registration is installed only when at least one component advertises notification support, and notification dispatch forwards events to each component's callback.

## Dependencies

The file depends on Linux ACPI, component framework, slab allocation, HDA codec APIs, `hda_local.h`, and `hda_component.h`. It exports symbols in namespace `SND_HDA_SCODEC_COMPONENT` for side-codec and HDA codec modules.

## Integration Points

HDA codec drivers call the manager init/bind/free functions as the master side. CS35L56 and TAS2781 side-codec drivers call `component_add()` with their own component ops and populate component slots during bind. PCM action handling is integrated by having the HDA codec driver call `hda_component_manager_playback_hook()`.

## Risks

Device-name matching is intentionally relaxed but still fragile: multi-digit bus numbers or unexpected ACPI/driver naming patterns can prevent binding. `HDA_MAX_COMPONENTS` caps the component array at four, so callers must not request more components than the storage can represent. Playback hooks run while holding the parent mutex, so side-codec hooks must avoid lock inversions or long blocking operations. ACPI notification install failures are warned but not fatal.

## Test and Build Signals

Build signals include component framework, ACPI conditionals, and HDA codec symbols resolving. Runtime signals include component matches being added, side-codec bind callbacks populating slots, playback actions reaching every bound amplifier in pre/main/post order, component unbind clearing slots, and ACPI notify handlers installing only on systems that support notifications.
