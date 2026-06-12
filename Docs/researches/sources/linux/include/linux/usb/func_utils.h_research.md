# Research: sources/linux/include/linux/usb/func_utils.h

## Purpose
This header provides utility macros and request allocation helpers for USB gadget function drivers.

## Important APIs/Data Structures
VLA layout macros `vla_group`, `vla_group_size`, `vla_item`, `vla_item_with_sz`, and `vla_ptr` compute aligned offsets with overflow checking. `alloc_ep_req` allocates a `usb_request` plus buffer, and `free_ep_req` frees the buffer then the endpoint request.

## Control Flow
VLA macros advance a per-group offset unless overflow sets it to `SIZE_MAX`. `free_ep_req` warns if the buffer is already missing, clears it, and calls `usb_ep_free_request`.

## Dependencies
It depends on USB gadget definitions and overflow helpers; `kfree` and `WARN_ON` are expected from kernel include context.

## Integration Points
Composite gadget functions use this to allocate endpoint requests and pack variable-sized per-function state.

## Risks
The macro-generated variables must be used in one lexical scope. Callers must use `req->length` after OUT alignment and must free only requests allocated by `alloc_ep_req`.

## Test/Build Signals
Signals include gadget function builds, allocation failure paths, endpoint OUT alignment tests, and overflow tests for large VLA groups.
