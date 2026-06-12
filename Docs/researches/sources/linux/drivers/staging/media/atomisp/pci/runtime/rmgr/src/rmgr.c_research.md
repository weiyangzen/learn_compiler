# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/rmgr/src/rmgr.c

## Purpose
This file implements the top-level CSS resource manager lifecycle for virtual-buffer pools.

## Important APIs/data structures
`ia_css_rmgr_init()` initializes `vbuf_ref`, `vbuf_write`, and `hmm_buffer_pool` by calling `ia_css_rmgr_init_vbuf()`. `ia_css_rmgr_uninit()` uninitializes the same pools in reverse order.

## Control flow
Init starts with `vbuf_ref`, then `vbuf_write`, then `hmm_buffer_pool`; on any error it calls `ia_css_rmgr_uninit()` to roll back and returns the error. Uninit always attempts all three uninitializations in reverse dependency order.

## Dependencies
It depends on `ia_css_rmgr.h`, the external vbuf pool symbols, and typed vbuf resource-manager implementations.

## Integration points
This is the entry point for host/common resource-manager startup. Frame or buffer code that uses vbuf pools relies on these pools being initialized.

## Risks
Uninit is called during partial init failure, so vbuf uninit functions must tolerate never-initialized pools. No null checks are performed on external pool pointers.

## Test/build signals
Tests should inject failure at each pool init step and verify rollback order, then validate normal init/uninit order and null/invalid pool pointer behavior according to vbuf implementation guarantees.
