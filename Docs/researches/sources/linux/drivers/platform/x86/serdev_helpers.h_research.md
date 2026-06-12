# Research: sources/linux/drivers/platform/x86/serdev_helpers.h

## Purpose
This header provides helper routines for platform x86 drivers that must instantiate serdev devices when ACPI tables describe UART-attached hardware with broken or missing `UartSerialBusV2()` resources. It locates the serdev controller created by ACPI quirk handling.

## Important APIs/Data Structures
The header defines two inline helpers: `get_serdev_controller_from_parent()` walks an existing physical device hierarchy, and `get_serdev_controller()` finds an ACPI serial controller by HID/UID before walking to the serdev controller. Both return a referenced `struct device *` or `ERR_PTR(-ENODEV)`.

## Control Flow
`get_serdev_controller()` obtains the first matching ACPI device, takes a reference on its first physical node, drops the ACPI reference, and delegates to `get_serdev_controller_from_parent()`. The child-walk helper looks for host `:0`, then the UART port suffix, then a named serdev controller, dropping the previous device reference at each step.

## Dependencies
The helpers depend on ACPI device lookup, physical-node mapping, device core reference counting, and child lookup by device name.

## Integration Points
Platform x86 quirk drivers can call this helper before creating a serdev client for Bluetooth or other UART-attached kernel devices. It is meant to pair with ACPI scan quirks that skip normal serial bus enumeration.

## Risks
The traversal is name-based and assumes the exact device hierarchy host -> UART controller -> port -> serdev controller. Callers must manage the returned reference. Failure messages use `pr_err`, so repeated probing failures can be noisy.

## Test/Build Signals
Build coverage is header-only and comes through including drivers. Runtime validation is successful lookup of the expected serdev controller device on systems with ACPI serial quirks.
