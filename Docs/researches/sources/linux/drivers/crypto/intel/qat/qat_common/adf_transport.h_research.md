# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_transport.h

## Purpose
Defines the public transport API used by other QAT driver subsystems to create rings, send messages, test congestion, and remove rings without exposing the internal ring or bank layout.

## Important APIs/data structures
Declares opaque `struct adf_etr_ring_data` and callback type `adf_callback_fn`. Public entry points are `adf_create_ring()`, `adf_ring_nearly_full()`, `adf_send_message()`, and `adf_remove_ring()`.

## Control flow
This header contributes no runtime logic. It establishes the call contract: clients create a ring with device/config metadata, use the returned `adf_etr_ring_data *` for transmit and congestion queries, and eventually remove it.

## Dependencies
Depends only on `adf_accel_devices.h` for the accelerator device definition and shared integer types.

## Integration points
Included by algorithm send helpers and by code that owns QAT service instances. `qat_algs_send.c` uses `adf_send_message()` and `adf_ring_nearly_full()`, while asymmetric code also includes it directly.

## Risks
The API exposes an opaque ring pointer but not its ownership or shutdown rules, so callers must already understand transport lifetime ordering from the implementation. The `num_mgs` parameter spelling in the declaration differs from `num_msgs` in the implementation, which is harmless to C compilation but can confuse readers and code search.

## Test/build signals
Build success for users of this header is the main signal. Runtime validation comes from successful ring allocation and message submission through the exported functions declared here.
