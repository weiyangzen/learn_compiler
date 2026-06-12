# Research: sources/linux/drivers/s390/cio/airq.c

## Purpose
`airq.c` implements adapter interrupt registration and interrupt-vector management for the s390 common I/O subsystem. It lets clients register per-ISC adapter interrupt handlers, dispatches thin interrupts to those handlers, and provides allocation/scanning helpers for adapter interrupt bit vectors.

## Important APIs/Data Structures
Global state includes one RCU-protected hlist per ISC in `airq_lists[]`, protected for updates by `airq_lists_lock`, and a DMA pool `airq_iv_cache` for cacheline-sized interrupt vectors. Public APIs include `register_adapter_interrupt()`, `unregister_adapter_interrupt()`, `init_airq_interrupts()`, `airq_iv_create()`, `airq_iv_release()`, `airq_iv_alloc()`, `airq_iv_free()`, and `airq_iv_scan()`. `struct airq_iv` fields include vector storage, optional availability bitmap, bitlock, pointer array, data array, flags, and allocation end marker.

## Control Flow
Registration validates the handler and ISC, allocates an LSI byte if the caller did not supply one, registers the ISC, and inserts the descriptor into the RCU hlist. Unregistration removes the descriptor, waits for RCU readers, unregisters the ISC, and frees the auto-allocated LSI byte.

`init_airq_interrupts()` installs a percpu handler for `THIN_INTERRUPT`. On interrupt, `do_airq_interrupt()` obtains `tpi_info` from interrupt registers, selects the ISC list, and calls each registered handler whose LSI byte is nonzero. Vector creation chooses cacheline DMA-pool storage, caller-supplied guest vector storage, or CIO DMA memory, then optionally allocates availability, bitlock, pointer, and data side arrays. Allocation/free update inverted bitmaps under `iv->lock`, and scan clears each found interrupt bit.

## Dependencies
The file depends on s390 adapter interrupt definitions, ISC registration, CIO DMA helpers, thin interrupt IRQ setup, RCU hlist traversal, DMA pools, inverted bit operations, and trace/debug hooks from CIO.

## Integration Points
QDIO, VFIO-CCW, and other adapter-interrupt users can register `struct airq_struct` handlers and allocate interrupt vectors. The low-level s390 interrupt path calls `do_airq_interrupt()` through the `THIN_INTERRUPT` IRQ.

## Risks
Handler dispatch checks only whether the LSI byte is nonzero, so clients must clear or manage their summary indicators correctly. RCU removal must complete before freeing handler-owned state. Interrupt vector flags define ownership: freeing a guest vector would be wrong, while failing to free allocated DMA memory leaks. The inverted bit operations are easy to misuse when extending allocation logic.

## Test/Build Signals
Build coverage requires CIO DMA, IRQ, ISC, and adapter interrupt headers. Runtime signals include successful `AIO` interrupt request, registered handlers receiving interrupts for their ISC, ISC reference counts balancing, vector allocation/free returning reusable bit ranges, scan clearing vector bits, and no use-after-free under handler unregister stress.
