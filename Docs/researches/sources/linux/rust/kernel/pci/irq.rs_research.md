# Research: sources/linux/rust/kernel/pci/irq.rs

## Purpose

This file wraps PCI interrupt vector allocation and IRQ registration for Rust PCI drivers. It ties allocated vectors to a bound PCI device and uses devres to free vector allocations automatically.

## Important APIs/Data Structures

`IrqType` enumerates INTx, MSI, and MSI-X flags. `IrqTypes` is a bitset builder with `all`, `with`, and raw conversion. `IrqVector<'a>` represents a valid vector index for a specific `Device<Bound>`.

`IrqVectorRegistration` is an internal devres-managed guard; its `Drop` calls `pci_free_irq_vectors`. `Device<Bound>` gains `alloc_irq_vectors`, `request_irq`, and `request_threaded_irq`.

## Control Flow

`alloc_irq_vectors` calls `IrqVectorRegistration::register`, which delegates to `pci_alloc_irq_vectors` with min/max counts and type flags. On success, the returned count defines an inclusive range from vector `0` to `count - 1`, and the guard is registered with devres. `IrqVector::try_into` turns a vector index into a generic `IrqRequest` by calling `pci_irq_vector`. The request helpers wrap that conversion in `pin_init_scope` and construct either `irq::Registration` or `irq::ThreadedRegistration`.

## Dependencies

The file depends on PCI bindings, `Device`, `device::Bound`, `devres`, `irq::{IrqRequest, Registration, ThreadedRegistration}`, `ARef`, `CStr`, `PinInit`, and error conversion helpers.

## Integration Points

This is re-exported by `pci.rs` so PCI drivers can allocate vectors during probe and then register handlers with the common Rust IRQ module. The lifetime on `IrqVector<'a>` prevents using a vector beyond the borrowed bound device reference.

## Risks

The code assumes `pci_alloc_irq_vectors` returns a positive count on success; the comments note `count >= min_vecs > 0`, but the function does not prevalidate that `min_vecs` is nonzero before calling C. Vector validity is tied to the devres guard, but the returned range itself does not own the guard; it relies on devres remaining attached to the device. `TryInto<IrqRequest>` can fail if `pci_irq_vector` rejects the vector.

## Test/Build Signals

Rustdoc examples show allocating all interrupt types and MSI/MSI-X-only sets. Runtime signals come from `pci_alloc_irq_vectors`, `pci_irq_vector`, and devres registration errors. No local KUnit tests are defined.
