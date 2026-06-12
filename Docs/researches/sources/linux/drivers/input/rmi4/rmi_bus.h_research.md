# Research: sources/linux/drivers/input/rmi4/rmi_bus.h

## Purpose

This header defines the RMI4 bus-facing function device and function handler structures, typed conversion helpers, transport access wrappers, debug flags, and public registration APIs.

## Important APIs/Data Structures

- `struct rmi_function` represents one discovered RMI function child, including device object, owning RMI device, function number/version, PDT-derived base addresses, IRQ position/count, and IRQ domain.
- `struct rmi_function_handler` wraps a Linux device driver with RMI function number and callback hooks for probe, config, reset, attention, suspend, and resume.
- Conversion helpers include `to_rmi_function()`, `to_rmi_function_handler()`, `to_rmi_driver()`, and `to_rmi_device()`.
- Inline transport wrappers `rmi_reset()`, `rmi_read()`, `rmi_read_block()`, `rmi_write()`, and `rmi_write_block()` call through `struct rmi_transport_dev` operations.
- Debug flags `RMI_DEBUG_CORE`, `RMI_DEBUG_XPORT`, `RMI_DEBUG_FN`, and `RMI_DEBUG_2D_SENSOR` select log classes.

## Control Flow

- The header itself has no executable flow, but it defines the callback model used by the RMI bus.
- Function handlers are registered through `rmi_register_function_handler()`, function devices through `rmi_register_function()`, and transports through APIs declared elsewhere.
- RMI register access flows through the inline wrappers to the physical transport operations.

## Dependencies

- Includes `<linux/rmi.h>` for `struct rmi_device`, `struct rmi_driver`, platform data, and transport declarations.
- Requires Linux device-driver infrastructure and IRQ-domain-aware function devices.
- Implemented primarily by `rmi_bus.c` and consumed by `rmi_driver.c` and function drivers.

## Integration Points

- Transport drivers use the read/write/reset wrappers indirectly through the core and functions.
- Function handlers implement this header's callback contract and bind to `struct rmi_function` devices.
- The physical driver uses these types to enumerate PDT functions and register children.

## Risks

- Inline wrappers assume transport ops are valid; missing ops become runtime `-ENODEV` style failures only if checked in the wrapper.
- Callback semantics are shared across all function handlers, so changing order or expectations affects the whole RMI stack.
- IRQ count/position fields must match the physical descriptor table or function attention handling will be wrong.

## Test/Build Signals

- Build signal: RMI core, transports, and function drivers compile against common struct definitions and wrappers.
- Runtime signal: `rmi_read*()`/`rmi_write*()` wrappers successfully access device registers through active transports.
- Function signal: handlers receive probe/config/reset/attention callbacks with correctly populated `struct rmi_function`.
