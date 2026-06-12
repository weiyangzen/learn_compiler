# Research: sources/linux/drivers/gpu/drm/i915/display/intel_opregion.c

## Purpose
This file implements Intel ACPI OpRegion support. It maps the firmware-shared OpRegion, exposes VBT/EDID data to display probing, handles ASLE interrupt work such as backlight updates, sends SWSCI BIOS notifications, and registers ACPI/video integration hooks.

## Important APIs/Data Structures
Major structures mirror firmware mailboxes: `opregion_header`, `opregion_acpi`, `opregion_swsci`, `opregion_asle`, `opregion_asle_ext`, and internal `struct intel_opregion`. Public APIs include `intel_opregion_setup()`, `intel_opregion_register()`, `intel_opregion_resume()`, `intel_opregion_suspend()`, `intel_opregion_cleanup()`, `intel_opregion_get_vbt()`, `intel_opregion_get_edid()`, `intel_opregion_notify_encoder()`, and `intel_opregion_notify_adapter()`.

## Control Flow
Setup reads the `ASLS` PCI config pointer, maps 8 KiB, validates the signature, assigns supported mailbox pointers, initializes SWSCI capabilities, and validates VBT from RVDA or mailbox 4. Registration installs an ACPI notifier and resumes firmware-visible state. Resume populates DIDL/CADL display lists, marks the driver ready, enables ASLE backlight handling, and notifies adapter D0. ASLE interrupts queue work that decodes ASLC request bits and updates backlight or returns failure bits for unsupported features. Suspend clears readiness, cancels ASLE work, and notifies adapter power state.

## Dependencies
The file depends on ACPI, PCI config registers, DMI quirks, debugfs, DRM EDID helpers, Intel ACPI device IDs, backlight, BIOS VBT validation, and DSM BIOS data discovery.

## Integration Points
OpRegion feeds VBT/EDID discovery, panel type quirks, firmware hotkey behavior, display power notifications, and debugfs dumping through `i915_opregion`.

## Risks
Firmware data is untrusted and platform-specific. Risks include invalid RVDA offsets/sizes, excessive SWSCI sleep values, unsupported port numbering for modern DDI ports, ACPI races around ASLE work, and quirks that decide whether OpRegion panel type should be trusted.

## Test/Build Signals
Requires `CONFIG_ACPI` for real functionality. Runtime signals include OpRegion version/mailbox debug logs, VBT validity logs, SWSCI timeout/error messages, ASLE backlight logs, and debugfs OpRegion contents.
