# Research: sources/linux/drivers/acpi/acpica/acevents.h

## Purpose
`acevents.h` declares the ACPICA event subsystem: fixed events, SCI handling, GPE discovery and dispatch, notify queueing, global lock support, region-handler installation, and `_REG` execution support.

## Important APIs/Data Structures
- Event init/detect entry points: `acpi_ev_initialize_events()`, `acpi_ev_install_xrupt_handlers()`, `acpi_ev_fixed_event_detect()`.
- Notify/GPE helpers: `acpi_ev_queue_notify_request()`, `acpi_ev_gpe_detect()`, `acpi_ev_enable_gpe()`, `acpi_ev_finish_gpe()`, `acpi_ev_gpe_dispatch()`.
- GPE block lifecycle: `acpi_ev_create_gpe_block()`, `acpi_ev_initialize_gpe_block()`, `acpi_ev_delete_gpe_block()`, `acpi_ev_walk_gpe_list()`.
- Region/address-space support: `acpi_ev_install_space_handler()`, `acpi_ev_address_space_dispatch()`, `acpi_ev_execute_reg_method()`.
- Macro `ACPI_GPE_IS_POLLING_NEEDED()` captures a key configuration-dependent enable path.

## Control Flow
The header reflects the event pipeline: initialize event infrastructure, install interrupt handlers, detect fixed events or GPE status, dispatch a GPE to either a method, handler, or implicit notify, and coordinate address-space handlers plus `_REG` callbacks for operation regions.

## Dependencies
It depends on namespace nodes, GPE block/register/event structures, operand objects, region setup callbacks, and hardware-dependent return wrappers. Many declarations are conditionally meaningful when reduced-hardware builds are disabled.

## Integration Points
This interface connects the `ev*.o` and `hw*.o` ACPICA modules to higher-level namespace and interpreter logic. It is also the core path for host-installed GPE handlers and operation-region access.

## Risks
The event layer is concurrency-heavy and hardware-facing. Interrupt ordering, enable-mask updates, edge-trigger polling quirks, and `_REG` execution ordering are all potential failure points. A bug here can manifest as missing wake events, storming GPEs, or deadlocks around global lock handling.

## Test/Build Signals
Build signals are the dedicated event object files in the ACPICA Makefile and the hardware-dependent wrappers in this header. Runtime validation depends on real platform behavior: event delivery, GPE masking/unmasking correctness, and region-handler execution under load.
