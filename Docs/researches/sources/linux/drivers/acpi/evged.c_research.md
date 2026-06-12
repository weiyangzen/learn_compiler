# Research: sources/linux/drivers/acpi/evged.c

## Purpose
This is the ACPI Generic Event Device driver for `ACPI0013`. It converts interrupt resources described in AML into threaded IRQ handlers that invoke firmware event methods.

## Important APIs/Data Structures
- `struct acpi_ged_device` owns the Linux device pointer and a list of active event registrations.
- `struct acpi_ged_event` records the GSI, resolved Linux IRQ number, target ACPI method handle, and list linkage for one event source.
- `acpi_ged_request_interrupt()` is the resource-walk callback that interprets `_CRS` IRQ resources and binds them to `_Exx`, `_Lxx`, or `_EVT` methods.
- `acpi_ged_irq_handler()` executes the selected AML method with the GSI number as the single argument.

## Control Flow
- `ged_probe()` allocates a `struct acpi_ged_device`, initializes its list, and walks `_CRS` resources.
- For each IRQ or extended IRQ resource, `acpi_ged_request_interrupt()` resolves the Linux IRQ, derives the preferred AML method name from trigger mode and GSI number, falls back to `_EVT` if needed, allocates an event object, and requests a threaded IRQ.
- Interrupt delivery runs `acpi_ged_irq_handler()`, which calls `acpi_execute_simple_method()` on the chosen handle.
- `ged_shutdown()` and `ged_remove()` free all requested IRQs and remove the event objects from the list.

## Dependencies
- ACPI resource parsing helpers such as `acpi_dev_resource_interrupt()` and `acpi_walk_resources()`.
- Platform driver core and managed allocation.
- IRQ registration APIs and standard list handling.

## Integration Points
- Firmware authors expose GED functionality through `_CRS` interrupts plus `_EVT` or specific `_Exx`/`_Lxx` AML methods.
- The driver is built in with `builtin_platform_driver`, so ACPI enumeration can bind GED devices during normal boot.

## Risks
- Probe fails the whole device if AML methods cannot be found or IRQ setup fails for any resource.
- The IRQ handler runs AML on interrupt events, so firmware latency or AML bugs directly affect event responsiveness.
- The method lookup prefers numbered edge/level handlers only for GSIs `0...255`; larger GSIs always use `_EVT`.

## Test/Build Signals
- Successful probe implies `_CRS` parsing succeeded and at least the infrastructure to request IRQs is present.
- Debug logs identify each bound `GSI -> IRQ` mapping.
- Runtime validation is that incoming interrupts trigger the expected AML side effects without repeated `IRQ method execution failed` errors.
