# Research: sources/linux/rust/kernel/io/resource.rs

## Purpose
This file wraps kernel `struct resource` values and exclusive resource reservations. It lets Rust code inspect resource ranges and request/release regions through RAII.

## Important APIs and Data Structures
- `pub struct Resource(Opaque<bindings::resource>)` transparently wraps a valid C resource.
- `Resource::from_raw` constructs a borrowed wrapper from a valid raw pointer.
- `Resource::request_region` calls `__request_region` and returns an owning `Region`.
- `Resource::size`, `start`, `name`, and `flags` expose resource metadata.
- `pub struct Region` owns a requested subregion and releases it on drop.
- `pub struct Flags(c_ulong)` wraps resource flags such as `IORESOURCE_IO`, `IORESOURCE_MEM`, `IORESOURCE_MEM_NONPOSTED`, and `IORESOURCE_MUXED`.

## Control Flow
`request_region` passes the parent resource, start, size, owned name pointer, and flags to C. A non-null return is stored with the `CString` so the name outlives the C resource record. `Region::drop` reads flags/start/size and chooses `release_mem_region` for memory resources or `release_region` otherwise.

## Dependencies
The module depends on resource C bindings, `CString`/`CStr`, `Opaque`, `NonNull`, kernel prelude types, and address aliases from `io.rs`.

## Integration Points
`io/mem.rs` uses `Resource` metadata to map MMIO and `Region` to provide exclusive mappings. Bus layers can expose borrowed resources to drivers through safe request objects. Flags interoperate with resource values read from C.

## Risks
`from_raw` requires callers to prove lifetime and exclusive access discipline. `request_region` stores a C pointer to the provided name, so retaining `CString` in `Region` is essential. `Region::drop` chooses release function from returned resource flags; unexpected flags could release through the wrong path. Flags do not mask invalid bits.

## Test/Build Signals
No local tests exist. Build signals include binding availability for resource helpers and successful use by `io/mem.rs` exclusive mapping paths.
