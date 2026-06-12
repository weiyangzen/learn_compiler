# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr_vbuf.h

## Purpose
This header defines the virtual-buffer resource manager interface and structures for pooled CSS/HMM buffer handles.

## Important APIs/data structures
`struct ia_css_rmgr_vbuf_handle` stores a virtual pointer, reference count, and size. `struct ia_css_rmgr_vbuf_pool` stores copy-on-write/recycle policy, pool size/index, and handle array. External pools are `vbuf_ref`, `vbuf_write`, and `hmm_buffer_pool`. APIs initialize/uninitialize pools, acquire/release handles, and retain/release reference counts.

## Control flow
The generic resource-manager init path initializes each external pool. Callers acquire handles from a pool, retain/release them by reference count, and return them to the pool when no longer needed.

## Dependencies
It depends on `ia_css_rmgr.h` for storage-class macros, type support, CSS types, and system-local pointer types.

## Integration points
`rmgr.c` initializes the declared pools. Inline or external implementations of the vbuf functions are selected by `__INLINE_RMGR__`.

## Risks
Reference count is `u8`, so excessive retains can overflow if not guarded by implementation. Pool pointers are extern and must be valid before `ia_css_rmgr_init()` runs.

## Test/build signals
Tests should initialize/uninitialize each pool, acquire/release until exhaustion, validate copy-on-write/recycle behavior, and exercise refcount retain/release boundaries.
