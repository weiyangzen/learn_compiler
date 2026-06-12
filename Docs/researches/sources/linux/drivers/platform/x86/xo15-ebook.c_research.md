# Research: sources/linux/drivers/platform/x86/xo15-ebook.c

## Purpose
`xo15-ebook.c` is an ACPI input driver for the OLPC XO-1.5 ebook/tablet-mode switch. It reports firmware state as the standard `SW_TABLET_MODE` input switch.

## Important APIs/Data Structures
`struct ebook_switch` stores the input device and physical path. The driver matches ACPI HID `XO15EBK`, evaluates ACPI method `EBK`, registers an input device with EV_SW/SW_TABLET_MODE, and supports resume through `ebook_switch_resume()`.

## Control Flow
On add, the driver allocates state and an input device, validates the ACPI ID, fills ACPI device name/class, registers the input device, sends the initial switch state, and enables wakeup if the ACPI wake GPE is valid. ACPI notifications `ACPI_FIXED_HARDWARE_EVENT` and `0x80` call `ebook_send_state()`, which evaluates `EBK`, reports `SW_TABLET_MODE` as the inverse of returned state, and syncs input. Resume re-sends the state.

## Dependencies
The file depends on the ACPI driver model, ACPI method evaluation, input subsystem switch events, PM sleep ops, wakeup GPE handling, and standard module ACPI registration.

## Integration Points
The ACPI core binds devices with HID `XO15EBK`. Desktop and tablet-mode userspace receives state through evdev/libinput as `SW_TABLET_MODE`.

## Risks
The state inversion is part of the hardware contract; changing it flips tablet-mode semantics. `ebook_send_state()` returns `-EIO` on ACPI evaluation failure, but notification handling only ignores the failure. Wake GPE enabling is conditional and assumes firmware wake data is correct. Manual allocation/free paths must match input registration state.

## Test/Build Signals
Build coverage requires ACPI and input support. Runtime checks should verify initial state reporting, event-driven updates for notification `0x80`, resume state refresh, wakeup enablement where ACPI advertises a GPE, and graceful handling of failed `EBK` evaluations.
