# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc36f.h

## Purpose
`clc36f.h` defines the NVC36F channel-control method ABI for non-stall interrupts, memory operations, TLB invalidation, access-counter clearing, and semaphores. The file is a low-level synchronization and memory-management contract for GP100-era and later behavior noted by its comments.

## Important APIs/data structures
`NVC36F_NON_STALL_INTERRUPT` carries a 32-bit interrupt handle. `NVC36F_MEM_OP_A` and `MEM_OP_B` specify targeted TLB invalidation or replay-cancel address/client fields. The header notes that GP100 replaced earlier `MEM_OP_A/B` functionality and moved previous behavior to `MEM_OP_C/D` with rearranged fields.

`NVC36F_MEM_OP_C` packs memory-barrier type, TLB invalidate scope, GPC enable/disable, replay mode, acknowledgement type, access type or page-table level, PDB aperture, and low PDB address bits. `NVC36F_MEM_OP_D` carries high PDB address bits and the operation selector, including membar, MMU TLB invalidate, targeted invalidate, L2 invalidates/flushes, wait-for-pending-reads, and access-counter clear. Semaphore methods provide address, 64-bit payload, and execute controls for acquire, release, strict/circular comparisons, logical operations, reductions, WFI release, timestamp release, and payload size.

## Control flow
The header explicitly documents an ordering constraint: `MEM_OP_D MUST be preceded by MEM_OPs A-C`. In practice, callers program the operand registers first, then issue `MEM_OP_D` with the operation code. Semaphore operations similarly require address and payload methods before `SEM_EXECUTE`.

No C functions run here; control is represented by method ordering on a channel and by operation fields that command the GPU to perform synchronization or memory-management actions.

## Dependencies
The file has no includes and uses the `_clc36f_h_` guard. It depends semantically on GPU virtual-memory management, replayable fault handling, GPC/MMU topology identifiers, L2 cache behavior, and channel semaphore memory.

## Integration points
This header is used by channel-management, VM, UVM-style replay cancellation, cache maintenance, and synchronization paths. Its fields connect page-table updates to TLB invalidation, memory barriers to ordering guarantees, access-counter maintenance to memory-management policy, and semaphores to CPU/GPU or GPU/GPU synchronization.

## Risks
The major risk is issuing memory operations with incomplete or mismatched operands. Reusing `MEM_OP_A/C` fields for different operation types means the same bit ranges have different interpretations; callers must select fields based on the final operation. TLB invalidate scope, PDB aperture, and replay cancel target errors can leave stale translations or cancel the wrong work. Semaphore acquire/release mistakes can deadlock a channel or wake waiters prematurely.

## Test/build signals
Compilation checks macro names only. Behavioral validation requires VM stress tests around page-table updates, targeted and global TLB invalidation, replay-cancel flows, L2 flush/invalidate paths, access-counter clear paths, and semaphore acquire/release with 32-bit and 64-bit payloads.
