# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_memfree.h

## Purpose
This header defines the public interface and shared structures for MTHCA mem-free ICM and doorbell management. It is the contract used by object-table owners and verbs code to acquire firmware-visible memory.

## Important APIs and Data Structures
`MTHCA_ICM_PAGE_SHIFT`, `MTHCA_ICM_PAGE_SIZE`, and `MTHCA_DB_REC_PER_PAGE` define the unit sizes. `struct mthca_icm_chunk`, `struct mthca_icm`, and `struct mthca_icm_table` describe allocated ICM backing memory and chunked object tables. `struct mthca_icm_iter` plus inline helpers walk DMA segments for firmware mapping. `struct mthca_db_page`, `struct mthca_db_table`, and `enum mthca_db_type` describe kernel doorbell allocation.

## Control Flow
Consumers allocate ICM directly with `mthca_alloc_icm()` or allocate a managed table with `mthca_alloc_icm_table()`. Object users call `mthca_table_get()` before creating a firmware object and `mthca_table_put()` after destroying it. Range helpers cover objects spanning several chunks. Doorbell users either map userspace pages with `mthca_map_user_db()` or allocate driver-owned records with `mthca_alloc_db()`.

## Dependencies
The header depends on Linux list, mutex, bitmap, scatterlist, DMA-address types, and forward declarations of `struct mthca_dev`, `struct mthca_uar`, and `struct mthca_user_db_table`.

## Integration Points
`mthca_memfree.c` implements these APIs. MR code uses table lookup for direct MTT writes, QP/CQ/SRQ code uses table get/put and DB allocation, and provider ucontext setup owns user DB table lifetime.

## Risks
The flexible-array `struct mthca_icm_table` requires allocation with the correct `num_icm`. Doorbell type values are encoded into hardware records, so changing enum values is ABI/hardware-sensitive. Iteration helpers assume nonempty valid chunks; callers must initialize iterators from a live `struct mthca_icm`.

## Test and Build Signals
Header changes should build every mem-free consumer. Useful signals are sparse/compile checks for struct layout and runtime object create-destroy loops that show table refcounts and doorbell records are balanced.
