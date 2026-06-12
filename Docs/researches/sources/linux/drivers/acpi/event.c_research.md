# Research: sources/linux/drivers/acpi/event.c

## Purpose
This file is the generic ACPI event fanout layer. It provides an in-kernel blocking notifier chain and, when networking is enabled, a generic-netlink multicast path for propagating ACPI bus events to userspace.

## Important APIs/Data Structures
- `acpi_notifier_call_chain()`, `register_acpi_notifier()`, and `unregister_acpi_notifier()` define the in-kernel notifier API.
- `struct acpi_bus_event` is populated and sent through the blocking notifier chain.
- Under `CONFIG_NET`, `struct acpi_genl_event` is the netlink payload and `acpi_event_genl_family` is the generic-netlink family definition.
- `acpi_bus_generate_netlink_event()` is the exported userspace-event transmitter.

## Control Flow
- Kernel producers call `acpi_notifier_call_chain()` with device class, bus ID, type, and data; the function constructs one `acpi_bus_event` and synchronously invokes registered notifiers.
- If `CONFIG_NET` is enabled, kernel producers can also call `acpi_bus_generate_netlink_event()`, which allocates an skb, attaches one `ACPI_GENL_ATTR_EVENT` payload, and multicasts it on the ACPI event family.
- `acpi_event_init()` runs at `fs_initcall` time, skips setup if ACPI is disabled, and registers the generic-netlink family when available.

## Dependencies
- ACPI core type definitions for bus events.
- Kernel notifier-chain infrastructure.
- Generic netlink and skb allocation under `CONFIG_NET`.
- `internal.h` for internal ACPI subsystem integration.

## Integration Points
- ACPI drivers such as the fan driver can use `acpi_bus_generate_netlink_event()` to notify userspace of state changes.
- In-kernel ACPI consumers can subscribe through the blocking notifier chain instead of polling device state.

## Risks
- The notifier chain is synchronous; slow or misbehaving listeners can delay the producer path.
- Netlink delivery is best effort: multicast send errors are ignored after message construction, so user listeners must tolerate loss.
- If `CONFIG_NET` is disabled, the netlink export becomes a no-op, which changes observability but not kernel functionality.

## Test/Build Signals
- `CONFIG_NET` controls whether real generic-netlink support is built or a stubbed path is used.
- Runtime evidence includes successful family registration and receipt of multicast events by userspace listeners.
- Failure to register the netlink family only emits a warning and does not fail ACPI initialization.
