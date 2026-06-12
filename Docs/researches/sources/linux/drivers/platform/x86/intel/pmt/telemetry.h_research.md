# Research: sources/linux/drivers/platform/x86/intel/pmt/telemetry.h

## Purpose
Defines the public client-facing contract for PMT telemetry endpoint discovery, registration, metadata lookup, and aligned telemetry reads.

## Important APIs/Data Structures
`struct telem_header` carries access type, size, GUID, and base offset. `struct telem_endpoint_info` returns the backing device and header for an endpoint id. Declared APIs enumerate endpoint ids, register/unregister endpoint references, find endpoints by device/GUID/position, and read qword or dword samples.

## Control Flow
The header has no executable flow. A client typically loops with `pmt_telem_get_next_endpoint()`, calls `pmt_telem_get_endpoint_info()` to inspect headers, registers an endpoint with `pmt_telem_register_endpoint()` or `pmt_telem_find_and_register_endpoint()`, reads samples, then calls `pmt_telem_unregister_endpoint()`.

## Dependencies
Forward declares `struct device` and `struct telem_endpoint`, while relying on standard kernel integer types from including translation units. The implementation lives in `telemetry.c`.

## Integration Points
Used by PMT telemetry clients that need direct MMIO sample access without owning the auxiliary VSEC device. The GUID and position lookup API lets drivers bind to a specific telemetry block instance under a known parent device.

## Risks
Callers are responsible for aligned reads and for unregistering endpoints after `-ENODEV`. The `pmt_telem_read32()` comment says qwords while the API reads dwords, so implementation should be treated as authoritative.

## Test/Build Signals
Build signals are unresolved telemetry symbols or missing prototypes in PMT clients. Runtime contract checks are return values: `0`, `-ENXIO`, `-EINVAL`, `-ENODEV`, and `-EPIPE`.
