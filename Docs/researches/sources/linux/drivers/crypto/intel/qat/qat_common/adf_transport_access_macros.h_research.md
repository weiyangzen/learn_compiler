# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_transport_access_macros.h

## Purpose
Provides the transport-layer constants and size/encoding macros that translate between software-visible message counts and the hardware ring encoding expected by QAT CSRs.

## Important APIs/data structures
Defines ring watermark values, coalescing timer bounds, empty-slot sentinel `ADF_RING_EMPTY_SIG`, legal ring and message sizes, conversion macros such as `ADF_MSG_SIZE_TO_BYTES()`, `ADF_SIZE_TO_RING_SIZE_IN_BYTES()`, `ADF_RING_SIZE_MODULO()`, `ADF_MAX_INFLIGHTS()`, and configuration builders `BUILD_RING_CONFIG()` and `BUILD_RESP_RING_CONFIG()`.

## Control flow
No executable control flow exists here. The macros shape the control flow in `adf_transport.c` by driving ring verification, coherent allocation sizing, wraparound arithmetic, interrupt thresholds, and CSR configuration values.

## Dependencies
Includes `adf_accel_devices.h` only for common driver type visibility. Bit encodings are self-contained.

## Integration points
Consumed by transport setup, VF interrupt handling, and debug helpers. Higher algorithm layers inherit these limits indirectly through ring allocation and backlog behavior.

## Risks
Several formulas are encoding-sensitive and non-obvious, especially `ADF_RING_SIZE_MODULO()` and `ADF_MAX_INFLIGHTS()`. Any future hardware encoding change must update these macros exactly or the driver will miscompute capacity and wrap boundaries. The empty-slot sentinel also couples software memory initialization to firmware response formatting.

## Test/build signals
Build-time macro expansion is the only direct signal. Runtime confidence comes from correct ring wraparound, valid CSR programming, and stable inflight accounting under load.
