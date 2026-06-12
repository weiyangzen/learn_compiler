# Research: sources/linux/include/xen/hvm.h

## Purpose
This header provides simple wrappers around Xen HVM operations, especially HVM parameter reads and callback-vector setup.

## Important APIs/Data Structures
`param_name` maps selected `HVM_PARAM_*` indices to readable strings for diagnostics. `hvm_get_parameter` fills `struct xen_hvm_param` for `DOMID_SELF`, invokes `HYPERVISOR_hvm_op(HVMOP_get_param, ...)`, logs failures, and returns the value through an output pointer. Macros `HVM_CALLBACK_VIA_TYPE_VECTOR`, `HVM_CALLBACK_VIA_TYPE_SHIFT`, and `HVM_CALLBACK_VECTOR(x)` compose callback vector values. It declares `xen_setup_callback_vector` and `xen_set_upcall_vector`.

## Control Flow
Callers request HVM parameters by index; on success the value is stored, and on failure the helper logs the parameter name/index and returns the hypervisor error. Callback setup code composes vector encodings and asks Xen to deliver upcalls through that vector.

## Dependencies
The header includes Xen HVM parameter public definitions and the architecture hypercall header. It also relies on kernel logging, `ARRAY_SIZE`, and fixed-width types from the broader include context.

## Integration Points
It integrates HVM guests with Xen store/console/event callback setup, HVM parameter discovery, and per-CPU upcall vector configuration.

## Risks
`param_name` only names a subset of parameters and reports unknown/reserved for others. `hvm_get_parameter` returns negative hypervisor errors that callers must handle. Callback vector encoding is bit-level ABI; wrong vector values can break event delivery.

## Test/Build Signals
Build signals include successful HVM guest compilation with hypercall support. Runtime signals include successful reads of store/console/callback HVM parameters and working event upcalls after vector setup.
