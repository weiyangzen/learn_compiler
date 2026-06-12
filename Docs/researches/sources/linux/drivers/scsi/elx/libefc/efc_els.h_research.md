# Research: sources/linux/drivers/scsi/elx/libefc/efc_els.h

## Purpose
Declares the ELS/CT/BLS discovery IO interface and the `struct efc_els_io_req` object used to track protocol exchanges.

## Important APIs/Data Structures
- `EFC_STATUS_INVALID` and `EFC_ELS_IO_POOL_SZ` define default error sentinel and pool size.
- `struct efc_els_io_req` contains list/refcount state, owning node, completion callback pointer, retry count, delay timer, display name, and embedded `struct efc_disc_io`.
- `efc_hw_srrs_cb_t` and `els_cb_t` define completion callback shapes.
- Declares all ELS request/accept/reject, CT, and BLS helper functions implemented in `efc_els.c`.

## Control Flow
State machines allocate/send ELS or CT IO through the declared helpers and later receive events posted by `efc_els_io_cleanup`. Responses and requests share the same IO tracking object but use different completion counters in the node.

## Dependencies
Requires libefc core types from `efclib.h` and FC protocol structures such as `fc_frame_header` and `fc_ct_hdr`. It also relies on kernel list, kref, timer, and integer types.

## Integration Points
`efc_device.c` and `efc_fabric.c` are the primary users. `efc_node.c` uses the response helpers when rejecting unsupported ELS/CT traffic or accepting ABTS. `efclib.c` sizes the ELS IO mempool with `EFC_ELS_IO_POOL_SZ`.

## Risks
The generic `void *cb` field must always match `efc_hw_srrs_cb_t` before completion. `efc_els_io_req` lifetime crosses timer and hardware callback contexts, so reference handling and delayed retry cancellation are critical.

## Test/Build Signals
Compile coverage should validate all helper prototypes against `efc_els.c`. Runtime signals include balanced ELS counters, empty ELS IO lists during shutdown, correct event posting on request and response completions, and no timer use-after-free during retry paths.
