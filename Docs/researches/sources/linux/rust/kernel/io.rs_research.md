# Research: sources/linux/rust/kernel/io.rs

## Purpose
This file defines the core Rust memory-mapped I/O abstraction. It separates raw mapped ranges, backend capabilities, typed locations, checked reads/writes, compile-time known-size access, and relaxed MMIO accessors.

## Important APIs and Data Structures
- Submodules: `mem`, `poll`, `register`, and `resource`.
- Type aliases `PhysAddr` and `ResourceSize` mirror kernel physical/resource address types.
- `pub struct MmioRaw<const SIZE: usize>` stores a base virtual address and maximum size.
- `pub struct Mmio<const SIZE: usize>` is the transparent checked MMIO view.
- `pub trait IoCapable<T>` supplies unsafe backend read/write primitives for a width.
- `pub trait IoLoc<T>` maps offsets or typed registers to an offset and I/O storage type.
- `pub trait Io` provides generic `try_read`, `try_write`, `try_update`, `write_reg`, and width-specific helpers.
- `pub trait IoKnownSize` enables infallible accessors with compile-time bounds checks.
- `pub struct RelaxedMmio<const SIZE: usize>` wraps `Mmio` with relaxed read/write bindings.

## Control Flow
`MmioRaw::new` checks that the actual mapped size covers the const minimum size. Runtime I/O methods call `io_addr`, which verifies bounds and alignment with `offset_valid`, then delegate to `IoCapable`. Infallible methods require `IoKnownSize` and call `io_addr_assert`, where `build_assert!` validates constant offsets. `Mmio::from_raw` converts a bus-owned raw mapping into an accessor view. `Mmio::relaxed` reinterprets the same mapping as `RelaxedMmio`.

## Dependencies
The file depends on generated C bindings for `readb/readw/readl/readq`, `write*`, relaxed variants, and address types. It also depends on `register::LocatedRegister`, kernel prelude/error codes, and compile-time assertions.

## Integration Points
Bus-specific code such as PCI or platform resources creates `MmioRaw` and exposes `Mmio`. `io/register.rs` plugs typed register locations into `IoLoc`. `io/mem.rs` maps device resources and dereferences to `Mmio`. Drivers use this file's methods for hardware register access.

## Risks
The raw mapping validity is not proven by `MmioRaw`; callers creating an `Mmio` must ensure the region is actually mapped and valid. Infallible methods are safe only when offsets are compile-time constants satisfying `build_assert!`. `try_update`/`update` are read-modify-write helpers but provide no locking or hardware synchronization. Relaxed accessors omit ordering guarantees and must be selected carefully.

## Test/Build Signals
Doctests show MMIO construction and checked access patterns. Build signals include compile-time bounds assertions for known-size access, cfg-gated 64-bit accessors, and binding availability for architecture I/O primitives.
