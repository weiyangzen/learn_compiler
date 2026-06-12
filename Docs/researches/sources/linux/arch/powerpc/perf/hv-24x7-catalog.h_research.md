# Research: sources/linux/arch/powerpc/perf/hv-24x7-catalog.h

## Purpose
Defines on-wire structures for the hypervisor 24x7 event catalog. These layouts let the kernel parse catalog metadata, event records, and offsets returned by the `H_GET_24X7_CATALOG_PAGE` hypervisor call.

## Important APIs/data structures
- `struct hv_24x7_catalog_page_0`: catalog header page with magic, lengths, version, and section offsets/counts.
- `HV_24X7_CATALOG_MAGIC`: expected `"24x7"` signature.
- `struct hv_24x7_event_data`: variable-length event record describing domain, group offsets, counter offset, state flags, group counts, and embedded strings.

## Control flow
- `hv-24x7.c` reads catalog pages into memory, interprets page 0 using `hv_24x7_catalog_page_0`, then walks event records as `hv_24x7_event_data`.
- Offsets and lengths from these structures drive range checks, string extraction, and sysfs attribute creation.

## Dependencies
- Uses packed big-endian fields, so consumers must convert with `be16_to_cpu()`, `be32_to_cpu()`, and `be64_to_cpu()`.
- Consumed by `hv-24x7.c` when validating and parsing hypervisor-provided catalog data.

## Integration points
- Serves as the binary contract between Linux perf and the hypervisor’s 24x7 catalog interface.
- Its event structure fields are used to synthesize perf sysfs events and descriptions.

## Risks
- Any mismatch with the hypervisor catalog format breaks parsing or can cause length/offset bugs.
- Variable-length records require careful bounds checking; `hv-24x7.c` contains explicit validation because these structures are not self-safe.

## Test/build signals
- Header-only file with packed on-wire layout means correctness depends on integration with live or emulated hypervisor catalog data.
- The explicit magic constant and offset/count fields indicate robust consumers are expected to validate incoming data rather than trust firmware blindly.
