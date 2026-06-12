# Research: sources/linux/include/acpi/hed.h

## Purpose
Declares the notifier interface for the ACPI Hardware Error Device, allowing clients to subscribe to ACPI hardware-error notifications.

## Important APIs/Data Structures
The public API is `register_acpi_hed_notifier()` and `unregister_acpi_hed_notifier()`, both operating on `struct notifier_block`.

## Control Flow
Clients register a notifier block; the HED implementation invokes the notifier chain when relevant ACPI hardware-error events arrive; clients unregister during teardown.

## Dependencies
Includes `linux/notifier.h` for notifier-chain types and callback conventions.

## Integration Points
Used by GHES/APEI and other ACPI error-reporting code that needs notification fanout from the Hardware Error Device.

## Risks
Notifier callbacks must obey the context and ordering constraints of the HED event path. Missing unregister can leave dangling callbacks after module removal.

## Test/Build Signals
Build signal is successful compilation of HED users. Runtime signal is notifier callback delivery during ACPI hardware-error events or injected error tests.
