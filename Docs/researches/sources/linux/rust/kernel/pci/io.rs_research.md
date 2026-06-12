# Research: sources/linux/rust/kernel/pci/io.rs

## Purpose

This file provides Rust PCI I/O support: typed access to PCI configuration space and safe lifetime management for mapped PCI BAR regions. It extends bound PCI devices with config-space and MMIO mapping helpers.

## Important APIs/Data Structures

`ConfigSpaceSize` distinguishes normal 256-byte and extended 4096-byte config space. `Normal` and `Extended` are marker types implementing `ConfigSpaceKind`. `ConfigSpace<'a, S>` implements the generic `io::Io` traits and supports `u8`, `u16`, and `u32` reads/writes via PCI config helpers.

`Bar<const SIZE: usize = 0>` owns a requested and ioremapped PCI BAR. It stores an `ARef<Device>`, an `MmioRaw<SIZE>`, and the BAR number, and dereferences to `Mmio<SIZE>`. `Device<Bound>` gains `iomap_region_sized`, `iomap_region`, `cfg_size`, `config_space`, and `config_space_extended`.

## Control Flow

BAR mapping validates the resource length, requests the region with `pci_request_region`, maps it with `pci_iomap`, wraps the returned address with `MmioRaw::new`, and returns a devres-managed `Bar`. Failure after region request releases the region, and failure after ioremap calls `pci_iounmap` plus `pci_release_region`. `Drop` always performs the release path.

Config-space access routes through `IoCapable` implementations. Reads and writes ignore the C helper return values in the infallible accessor surface, while the surrounding `Io` bounds enforce valid access sizes and offsets. `config_space_extended` checks the device reports 4096-byte config space before returning an extended view.

## Dependencies

The file depends on PCI bindings, `device::Bound`, `devres::Devres`, `io::{Io, IoCapable, IoKnownSize, Mmio, MmioRaw}`, `ARef`, `CStr`, and error constants such as `EINVAL`, `ENOMEM`, and `EBUSY`.

## Integration Points

`pci.rs` re-exports the config-space and BAR types. Driver probe code typically calls `Device<Core>::enable_device_mem`, transitions to bound context through device infrastructure, and then uses `iomap_region` to create devres-backed MMIO. The resulting `Mmio` integrates with the generic Rust I/O framework.

## Risks

Config-space C helper failures are ignored by design for the generic `Io` interface, so callers needing explicit PCI config errors do not get them here. BAR resource length is cast to `usize`, which assumes the resource fits addressable Rust memory size on the target. `Bar` release must exactly pair successful request/iomap operations; the constructor carefully handles partial failures. The extended config-space view depends on `cfg_size` being one of two known values and panics via `unreachable!` otherwise.

## Test/Build Signals

Build signals include trait implementations for `u8`, `u16`, and `u32` config accesses and const known sizes for config-space markers. Runtime error signals come from resource length, request, map, and extended-space checks. No local tests are present.
