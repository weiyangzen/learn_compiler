# Research: sources/linux/tools/perf/util/powerpc-vpadtl.h

## Purpose
`powerpc-vpadtl.h` declares the public entry point and private auxtrace payload layout constants for PowerPC VPA DTL decoding.

## Important APIs/Data Structures
- `POWERPC_VPADTL_TYPE` indexes the PMU type value inside auxtrace-info private data.
- `VPADTL_AUXTRACE_PRIV_MAX` and `VPADTL_AUXTRACE_PRIV_SIZE` define the auxtrace private payload size.
- `powerpc_vpadtl_process_auxtrace_info()` initializes decoder state from an auxtrace-info event.

## Control Flow
Perf session code calls `powerpc_vpadtl_process_auxtrace_info()` when it sees the matching auxtrace info record. The implementation uses the enum index to read private metadata and install auxtrace callbacks.

## Dependencies
- Forward declarations for `union perf_event`, `struct perf_session`, and `struct perf_pmu`.
- Uses `u64`, so consumers must have Linux/perf type definitions in scope through surrounding includes.

## Integration Points
- Shared between the auxtrace dispatch path and the PowerPC VPA DTL implementation.
- Defines the ABI-sized private payload expected in recorded auxtrace info.

## Risks
- The minimum-size check in the implementation depends on these enum values; inserting fields requires careful compatibility handling.
- Header does not include the type header for `u64`, relying on include order.

## Test/Build Signals
- Build coverage comes from the PowerPC VPA DTL implementation and auxtrace dispatch code.
- Runtime coverage requires perf data containing VPA DTL auxtrace info.
