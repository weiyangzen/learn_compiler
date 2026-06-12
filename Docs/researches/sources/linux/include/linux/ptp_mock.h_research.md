# Research: sources/linux/include/linux/ptp_mock.h

## Purpose
Declares a mock PTP Hardware Clock helper for virtual network devices and tests.

## Important APIs/Data Structures
The opaque type is `struct mock_phc`. APIs are `mock_phc_create()`, `mock_phc_destroy()`, and `mock_phc_index()`.

## Control Flow
When `CONFIG_PTP_1588_CLOCK_MOCK` is enabled, callers can create and query a mock PHC. Otherwise creation returns `NULL`, destruction is a no-op, and index lookup returns `-1`.

## Dependencies
References `struct device`; no heavy includes are needed.

## Integration Points
Virtual network devices and test drivers can expose PHC-like timestamping without real hardware.

## Risks
Callers must treat `NULL` and `-1` as unsupported and avoid assuming a PHC exists.

## Test/Build Signals
Build with mock PHC enabled and disabled; virtual device tests should verify creation, index reporting, and cleanup.
