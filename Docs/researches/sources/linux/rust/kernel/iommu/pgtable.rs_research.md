# Research: sources/linux/rust/kernel/iommu/pgtable.rs

## Purpose
This file wraps the kernel `io-pgtable` API for Rust. It supports allocation, mapping, unmapping, and ARM64 LPAE S1 configuration access for IOMMU page tables.

## Important APIs and Data Structures
- `pub mod prot` exposes IOMMU protection flags: `READ`, `WRITE`, `CACHE`, `NOEXEC`, `MMIO`, and `PRIVILEGED`.
- `pub struct Config` describes page-table quirks, supported page sizes, address sizes, and coherent walks.
- `pub trait IoPageTableFmt` binds a Rust marker type to a C `io_pgtable_fmt`.
- `pub struct IoPageTable<F>` owns a non-null `io_pgtable_ops` pointer for format `F`.
- `IoPageTable::new` creates a device-managed page table; `new_raw` creates one with explicit lifetime safety.
- `raw_ops`, `raw_pgtable`, and `raw_cfg` expose underlying C structures.
- `map_pages` and `unmap_pages` call C ops and return partial progress.
- `ARM64LPAES1` is the supported marker format, with `ttbr` and `mair` accessors.

## Control Flow
Creation builds a `bindings::io_pgtable_cfg`, installs no-op TLB flush callbacks, and calls `alloc_io_pgtable_ops`. Mapping fetches the non-null `map_pages` function pointer, passes IOVA, physical address, page size/count, protection, allocation flags, and captures the mapped byte count. Unmapping fetches `unmap_pages` and returns the unmapped prefix length. Drop frees the C ops object.

## Dependencies
The file depends on `bindings` for io-pgtable, IOMMU flags, and format constants; `Device<Bound>` and `Devres`; allocation flags; `PhysAddr`; `to_result`; and `container_of!`.

## Integration Points
GPU firmware or device drivers that manage their own IOTLB can allocate page tables, map physical memory, obtain TTBR/MAIR, and program device hardware. `Devres` integration ties page-table lifetime to device unbind when desired.

## Risks
Safety requirements around concurrent access and live hardware use are substantial. Callers must serialize overlapping map/unmap ranges, ensure no overlapping mappings on map, flush TLBs externally before use, and stop hardware before dropping a live table. The no-op flush ops are only appropriate for current users whose firmware performs invalidation. `map_pages` can return both partial progress and an error, so callers must handle cleanup.

## Test/Build Signals
No local tests are present. Build signals include successful binding to io-pgtable structures, the `ARM_64_LPAE_S1` format constant, and function-pointer field names. Runtime validation must come from driver-level mapping/unmapping tests.
