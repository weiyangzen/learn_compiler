# Research: sources/linux/include/linux/rio.h

## Purpose
This header defines the core RapidIO bus, device, master-port, switch, messaging, doorbell, DMA, and enumeration interfaces. It is the main in-kernel contract between RapidIO core, master-port hardware drivers, switch drivers, and RIO device drivers.

## Important APIs/data structures
Key constants cover invalid destination IDs, route entries, maximum ports/resources/mailboxes/message sizes, resource numbering, component tags, and RIO resource flags. Core structures include `rio_switch`, `rio_switch_ops`, `rio_dev`, `rio_msg`, `rio_dbell`, `rio_mport`, `rio_net`, `rio_mport_attr`, `rio_ops`, `rio_driver`, `union rio_pw_msg`, optional DMA extension/data structures, `rio_scan`, and `rio_scan_node`. Public functions cover mport initialization/registration, mailbox open/close, and mport attribute query.

## Control flow
Master-port drivers provide `rio_ops` for local and remote config-space access, doorbells, mailboxes, port-write enablement, inbound/outbound mappings, and attribute queries. The RapidIO core registers mports, enumerates or discovers networks through `rio_scan`, creates `rio_dev` objects, binds `rio_driver` instances, and dispatches doorbell/message/port-write callbacks.

## Dependencies
The header depends on types, ioport resources, lists, errno, device model, RapidIO registers, module device tables, and optionally DMA engine types under `CONFIG_RAPIDIO_DMA_ENGINE`.

## Integration points
It integrates RapidIO hardware controllers, switch routing management, bus enumeration/discovery, Linux device/driver model binding, mailbox and doorbell messaging, port-write error management, and optional DMA engine support.

## Risks
RapidIO topology state is distributed across mports, networks, switches, and devices; incorrect destid/hopcount/routing-table data can misroute transactions. Callback lifetimes and device state atomics must be respected. DMA fields include 66-bit RapidIO addresses split across low and upper fields, which are easy to mishandle.

## Test/build signals
Build signals include RapidIO core, mport drivers, and RIO device drivers compiling. Runtime signals include mport registration, fabric enumeration/discovery, config reads/writes, driver binding, mailbox/doorbell callbacks, switch route programming, port-write handling, and DMA transfer validation when enabled.
