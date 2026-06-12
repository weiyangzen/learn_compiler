# Research: sources/linux/drivers/gpu/drm/i915/display/intel_opregion.h

## Purpose
This header exposes the ACPI OpRegion interface used by display initialization, suspend/resume, encoder power notification, VBT/EDID probing, and debugfs registration.

## Important APIs/Data Structures
It forward declares `struct intel_connector`, `struct intel_display`, and `struct intel_encoder`. When `CONFIG_ACPI` is enabled, it declares setup/cleanup, register/unregister, resume/suspend, ASLE interrupt helpers, SWSCI notification helpers, panel type lookup, EDID/VBT accessors, headless SKU detection, and debugfs registration. Without ACPI, inline stubs return neutral values such as `0`, `false`, `NULL`, or `-ENODEV`.

## Control Flow
There is no local runtime flow. The conditional compilation block selects either real OpRegion integration or no-op behavior at build time.

## Dependencies
The header includes PCI and Linux types for `pci_power_t`, `size_t`, and basic scalar types. It relies on opaque Intel display structures to avoid exposing mailbox internals.

## Integration Points
Callers can unconditionally call OpRegion APIs regardless of ACPI support. The stubs isolate the rest of the display code from `CONFIG_ACPI` conditionals.

## Risks
Stub behavior must match callers' expectations. For example, panel type lookup returns `-ENODEV`, while setup returns success; code must interpret these as absence of ACPI OpRegion rather than hard failure.

## Test/Build Signals
Build should pass both with and without `CONFIG_ACPI`. Runtime behavior for mailbox parsing and notifications belongs to `intel_opregion.c`.
