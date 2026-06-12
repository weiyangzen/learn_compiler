# Research: sources/linux/rust/kernel/io/mem.rs

## Purpose
This file maps device resources into MMIO accessors. It provides device-managed initializers for ordinary and exclusive I/O memory mappings and dereferences them to `Mmio`.

## Important APIs and Data Structures
- `pub struct IoRequest<'a>` pairs a bound device with a resource.
- `IoRequest::iomap_sized`, `iomap`, `iomap_exclusive_sized`, and `iomap_exclusive` create devres-backed mappings.
- `pub struct IoMem<const SIZE: usize>` owns a mapped `MmioRaw<SIZE>` and unmaps it on drop.
- `pub struct ExclusiveIoMem<const SIZE: usize>` owns an `IoMem` plus a reserved `Region`.
- Both memory types implement `Deref<Target = Mmio<SIZE>>`.

## Control Flow
An `IoRequest` is created by a bus layer after validating a resource belongs to a device. Mapping reads the resource size and start, rejects zero size, selects `ioremap_np` when the resource has `IORESOURCE_MEM_NONPOSTED`, otherwise calls `ioremap`, then wraps the returned address in `MmioRaw`. Exclusive mapping first calls `request_region`; failure means `EBUSY`. Both mapping constructors are wrapped in `Devres::new` so the bound device owns cleanup.

## Dependencies
The file depends on `Device<Bound>`, `Devres`, `Resource`, `Region`, resource flags, `Mmio`, `MmioRaw`, C `ioremap`, `ioremap_np`, and `iounmap` bindings, plus string conversion for region names.

## Integration Points
Platform and similar bus devices expose `IoRequest` values to drivers, which then map hardware registers and call methods from `io.rs`. Exclusive mappings integrate with `io/resource.rs` region reservation to prevent overlapping use.

## Risks
The safety of `IoRequest::new` is delegated to bus code. Mapping size conversion can fail on architectures where resource size exceeds addressable virtual mapping size. Region names must be converted to owned `CString` because C stores the pointer. `IoMem` assumes every successful mapping is valid for `iounmap`.

## Test/Build Signals
Documentation examples show sized and unsized mapping usage. Build signals include availability of devres, resource, and ioremap bindings, plus compile-time use of `Mmio<SIZE>` accessors.
