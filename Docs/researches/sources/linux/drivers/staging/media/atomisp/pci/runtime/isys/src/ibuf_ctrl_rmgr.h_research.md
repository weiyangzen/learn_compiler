# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/ibuf_ctrl_rmgr.h

## Purpose
This private header defines input-buffer resource-manager limits and handle/accounting structures for ISYS ibuf allocation.

## Important APIs/data structures
Constants are `MAX_IBUF_HANDLES`, `MAX_INPUT_BUFFER_SIZE`, and `IBUF_ALIGN`. `ibuf_handle_t` records `start_addr`, `size`, and `active`. `ibuf_rsrc_t` records free range, active/allocated counts, and the fixed handle array.

## Control flow
The implementation initializes one `ibuf_rsrc_t`, allocates aligned regions by creating or reusing handles, and releases by marking handles inactive.

## Dependencies
It relies on CSS integer types and `bool` from included translation units.

## Integration points
`ibuf_ctrl_rmgr.c` implements allocation using these structures. `virtual_isys.c` uses the public ISYS ibuf acquire/release wrappers for stream channel buffers.

## Risks
The allocator is simple and does not compact or split freed memory; released handles are reused only if their size is large enough. Exhaustion can occur from fragmentation or handle count even when total memory might be adequate.

## Test/build signals
Tests should check alignment, handle reuse, max-handle exhaustion, max-buffer exhaustion, and release of unknown start addresses.
