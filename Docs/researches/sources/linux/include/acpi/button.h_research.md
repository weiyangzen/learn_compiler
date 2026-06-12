# Research: sources/linux/include/acpi/button.h

## Purpose
Provides ACPI hardware IDs for power, lid, and sleep buttons plus a lid-state helper for code that needs to query whether the lid is open.

## Important APIs/Data Structures
Defines `ACPI_BUTTON_HID_POWER`, `ACPI_BUTTON_HID_LID`, `ACPI_BUTTON_HID_SLEEP`, and `acpi_lid_open()`. The function is real when `CONFIG_ACPI_BUTTON` is enabled and an inline default otherwise.

## Control Flow
Compile-time control chooses between the external ACPI button implementation and a stub returning open (`1`) when the button driver is unavailable.

## Dependencies
Uses `IS_ENABLED(CONFIG_ACPI_BUTTON)` and otherwise has no heavy dependencies.

## Integration Points
Used by input, display, power-management, and platform code that reacts to ACPI lid/button devices or wants a conservative lid-open query.

## Risks
The stub can make non-button builds behave as if a lid is always open. Callers that need authoritative lid state must ensure the button driver is enabled.

## Test/Build Signals
Build signal is successful compilation with and without `CONFIG_ACPI_BUTTON`. Runtime signal is correct lid state from ACPI button events on systems with lid hardware.
