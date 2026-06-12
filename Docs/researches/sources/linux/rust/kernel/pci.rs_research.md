# Research: sources/linux/rust/kernel/pci.rs

## Purpose

This file is the top-level Rust abstraction for PCI bus drivers and PCI devices. It wires Rust driver traits into `struct pci_driver`, defines PCI device-id table support, re-exports PCI ID/MMIO/IRQ helpers, and wraps `struct pci_dev`.

## Important APIs/Data Structures

`Adapter<T: Driver>` implements the shared driver registration traits for `bindings::pci_driver`. `DeviceId` wraps `pci_device_id` and has constructors matching common C macros: `from_id`, `from_class`, and `from_class_and_vendor`. `IdTable<T>` and `pci_device_table!` integrate with generic device-id tables and module aliases.

`Driver` requires an `IdInfo` type, an `ID_TABLE`, and a `probe` method returning `PinInit<Self, Error>`. `unbind` is optional. `Device<Ctx>` wraps `pci_dev`, supports context conversions, and exposes vendor/device/revision/subsystem IDs, class, BAR resource metadata, `enable_device_mem`, and `set_master`.

## Control Flow

Registration initializes the C `pci_driver` fields, including probe/remove callbacks and ID table, then calls `__pci_register_driver`. The C bus invokes `probe_callback`, which casts the `pci_dev`, casts the matched ID, retrieves Rust `IdInfo`, calls `T::probe`, and stores pinned driver data with device drvdata. `remove_callback` retrieves that driver data and calls `T::unbind`; final resource cleanup is expected through `Drop` and devres.

## Dependencies

The file depends on `bindings` PCI APIs, `device` context abstractions, `device_id`, `driver` registration traits, `from_result`/`to_result`, `container_of!`, `ARef` refcount infrastructure, and submodules `pci::id`, `pci::io`, and `pci::irq`.

## Integration Points

PCI drivers enter through `module_pci_driver!`. `Device<Core>` implements `dma::Device`, enabling DMA helpers. `AsRef<device::Device<Ctx>>` and `TryFrom<&device::Device<Ctx>>` connect generic device APIs with PCI-specific methods. The submodules extend `Device<Bound>` with config-space, BAR mapping, and IRQ-vector allocation methods.

## Risks

The callbacks rely on PCI core providing valid pointers and on `set_drvdata` succeeding before removal. The `TryFrom` conversion depends on `dev_is_pci` and `container_of!` matching the C embedding layout. Refcounting uses `pci_dev_get`/`pci_dev_put`, so incorrect context or raw pointer misuse would leak or prematurely release devices. BAR index validation is delegated to `Bar::index_is_valid`.

## Test/Build Signals

Rustdoc examples show ID table declaration and a minimal driver implementation. Build-time layout checks use `offset_of!`; runtime error signals come from PCI registration and enable helpers through `to_result`. No local KUnit tests appear.
