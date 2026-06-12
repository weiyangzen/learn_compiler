# Research: sources/linux/drivers/firmware/qcom/qcom_tzmem.c

## Purpose
This file implements a TrustZone-safe memory allocator for Qualcomm firmware drivers. It provides coherent, physically contiguous buffers suitable for secure firmware access and can optionally register those buffers through Qualcomm SHM Bridge.

## Important APIs/Data Structures
`struct qcom_tzmem_pool` owns a `gen_pool`, allocated areas, policy, growth settings, and lock. `struct qcom_tzmem_area` tracks DMA-coherent backing allocations and optional SHM Bridge handles. `struct qcom_tzmem_chunk` tracks individual allocations in a global radix tree. Public APIs are `qcom_tzmem_pool_new()`, `devm_qcom_tzmem_pool_new()`, `qcom_tzmem_pool_free()`, `qcom_tzmem_alloc()`, `qcom_tzmem_free()`, `qcom_tzmem_to_phys()`, and `qcom_tzmem_enable()`. SHM Bridge mode also exports create/delete helpers.

## Control Flow
`qcom_tzmem_enable()` records the device and performs mode-specific initialization. Pool creation validates policy, creates a best-fit gen_pool, and optionally preallocates memory. Allocation page-aligns size, creates a chunk record, tries gen_pool allocation, grows the pool according to policy if needed, and inserts the allocation into the radix tree. Freeing removes the chunk from the radix tree and returns the range to the owning gen_pool. Pool destruction warns if chunks remain, tears down SHM Bridge registrations, frees coherent areas, and destroys the gen_pool.

## Dependencies
The allocator depends on DMA coherent allocation, generic allocator, radix tree, spinlocks, cleanup helpers, and SCM SHM Bridge calls in SHM Bridge mode. SHM Bridge mode also depends on DT machine compatibility checks and SCM availability during initialization.

## Integration Points
`qcom_scm.c` enables TZMem during SCM probe and creates the main SCM mempool. SCM transports use TZMem for extended arguments, and higher-level SCM/QSEECOM/UEFI/ICE paths use it for buffers passed to TrustZone.

## Risks
`qcom_tzmem_dev` is global and only one device may enable the allocator. Atomic allocation paths can grow the pool only if the underlying DMA allocation succeeds with the provided GFP flags, which is unlikely for some contexts. `qcom_tzmem_to_phys()` scans allocations and returns 0 on failure, so callers must not treat 0 as a valid shared address. SHM Bridge mode has platform blacklisting because broken firmware can hang or reset.

## Test/Build Signals
Build coverage depends on `CONFIG_QCOM_TZMEM` and one allocator mode. Runtime signals include successful SCM probe, successful TZMem pool creation, correct physical address translation, no warnings on freeing unowned addresses or nonempty pools, and successful SHM Bridge enable/create/delete on supported machines.
