# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_compression.h

## Purpose
This header defines the shared state for QAT compression instances and provides a small capability helper used to decide whether a device exposes compression support.

## Important APIs / Data Structures
- `struct qat_compression_instance` packages the DC TX/RX rings, owning `adf_accel_dev`, reference counter, backlog state, and shared `adf_dc_data`.
- `QAT_COMP_MAX_SKID` defines the 4 KiB overflow/skid buffer size used by the service implementation.
- `adf_hw_dev_has_compression()` checks `accel_capabilities_mask` and returns whether the hardware advertises compression.

## Control Flow
There is no active logic beyond the inline capability check. Callers include the header to size instance objects and to gate service setup against hardware capabilities.

## Dependencies
- Depends on `adf_accel_devices.h` for accelerator and ring types.
- Depends on `qat_algs_send.h` for backlog/request plumbing used by the instance structure.

## Integration Points
- Included by compression service code and algorithm code that needs `struct qat_compression_instance`.
- The inline helper reflects the hardware capability contract established by QAT hardware-data initialization.

## Risks
- The capability helper uses inverted capability-mask semantics; misuse by callers unfamiliar with that convention could misread the result.
- Structure layout changes must stay aligned with code in `qat_compression.c` and request submission paths.

## Test / Build Signals
- Header-only file; correctness is mostly compile-time.
- Build failures would surface if dependent QAT transport or backlog types change incompatibly.
