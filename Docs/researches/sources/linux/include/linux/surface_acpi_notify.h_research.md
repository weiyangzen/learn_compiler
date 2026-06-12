# Research: sources/linux/include/linux/surface_acpi_notify.h

## Purpose
Declares the Surface ACPI Notify client interface for discrete GPU ACPI events not handled directly by the SAN driver.

## Important APIs/data structures
`struct san_dgpu_event` describes category, target, command, instance, payload length, and payload pointer. APIs include `san_client_link()`, `san_dgpu_notifier_register()`, and `san_dgpu_notifier_unregister()`.

## Control flow
A Surface client links to the SAN device, registers a notifier block, receives `san_dgpu_event` notifications for discrete GPU ACPI events, and unregisters the notifier during teardown.

## Dependencies
Depends on notifier chains, device objects, fixed-width integer types, and the Surface ACPI Notify driver.

## Integration points
Used by Microsoft Surface platform drivers that need SAN-mediated dGPU event notifications.

## Risks
Notifier payload lifetime and length must be respected by clients. Client link ordering must ensure the SAN provider exists before notifications are expected.

## Test/build signals
Surface platform builds, notifier register/unregister tests, ACPI event delivery on supported hardware, and suspend/resume notification behavior are relevant signals.
