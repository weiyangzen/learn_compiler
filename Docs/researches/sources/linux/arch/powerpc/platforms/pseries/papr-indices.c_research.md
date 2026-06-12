# Research: sources/linux/arch/powerpc/platforms/pseries/papr-indices.c

## Purpose
Implements `/dev/papr-indices`, exposing sequence-based RTAS retrieval of index data plus direct dynamic-indicator and dynamic-sensor operations to userspace.

## Important APIs/data structures
- Sequence retrieval state: `struct rtas_get_indices_params`.
- RTAS helpers: `rtas_ibm_get_indices()`, `papr_dynamic_indicator_ioc_set()`, `papr_dynamic_sensor_ioc_get()`.
- Sequence callbacks: `indices_sequence_begin()`, `indices_sequence_end()`, `indices_sequence_fill_work_area()`.
- Handle/device entry points: `papr_indices_create_handle()`, `papr_indices_handle_read()`, `papr_indices_dev_ioctl()`.
- Shared retrieval helpers come from `papr-rtas-common.h`.

## Control flow
- `papr_indices_init()` verifies that all three required RTAS functions are implemented and registers the misc device.
- `PAPR_INDICES_IOC_GET` creates an immutable blob handle:
  - read `is_sensor` and `indice_type` from userspace;
  - allocate a work area under `rtas_ibm_get_indices_lock`;
  - repeatedly call `ibm,get-indices` until complete, retrying whole sequences if firmware returns `RTAS_SEQ_START_OVER`;
  - attach the accumulated blob to an anon-inode FD.
- `papr_indices_handle_read()` enforces minimum read buffer size equal to `RTAS_GET_INDICES_BUF_SIZE`, because firmware does not report bytes written and the implementation stores full work-area chunks.
- `PAPR_DYNAMIC_INDICATOR_IOC_SET` and `PAPR_DYNAMIC_SENSOR_IOC_GET` build a work area containing a length-prefixed location code string, then call the corresponding RTAS function under its dedicated mutex.

## Dependencies
- RTAS functions `ibm,get-indices`, `ibm,set-dynamic-indicator`, and `ibm,get-dynamic-sensor-state`.
- Shared sequence/blob machinery from `papr-rtas-common.c`.
- UAPI `papr-indices.h` definitions and RTAS work-area helpers.

## Integration points
- Exposes a misc device for control ioctls and anon-inode handles for readout.
- Shares the common sequence file-interface implementation with physical attestation and similar PAPR devices.

## Risks
- Index retrieval serializes full sequences with a mutex because interleaving different queries would disrupt firmware state.
- Because firmware does not return actual byte counts for `ibm,get-indices`, the interface copies whole fixed-size work areas, pushing format interpretation to userspace.
- Dynamic indicator/sensor helpers rely on strict location-code string validation and exact PAPR work-area layout.

## Test/build signals
- Device registration only occurs when all required RTAS tokens exist.
- Runtime logs reveal sequence retries (`RTAS_SEQ_START_OVER`) and unexpected firmware statuses.
