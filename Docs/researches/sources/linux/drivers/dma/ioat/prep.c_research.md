# Research: sources/linux/drivers/dma/ioat/prep.c

## Purpose
`prep.c` builds IOAT hardware descriptors for all supported transaction types. It translates DMAengine memcpy/XOR/PQ/interrupt requests into ring entries, manages extended and super-extended descriptor usage, and leaves submission serialized under the channel prep lock.

## Important APIs/Data Structures
- Entry points exposed to DMAengine: `ioat_dma_prep_memcpy_lock()`, `ioat_prep_interrupt_lock()`, `ioat_prep_xor()`, `ioat_prep_xor_val()`, `ioat_prep_pq()`, `ioat_prep_pq_val()`, `ioat_prep_pqxor()`, and `ioat_prep_pqxor_val()`.
- Descriptor address helpers: `xor_set_src()`, `pq_set_src()`, `pq16_set_src()`, `pq_get_src()`, and `pq16_get_src()`.
- `ioat3_alloc_sed()` allocates super-extended descriptors for 16-source PQ on capable hardware.
- Internal builders `__ioat_prep_xor_lock()`, `__ioat_prep_pq_lock()`, and `__ioat_prep_pq16_lock()` implement the multi-descriptor packing rules.

## Control Flow
- Every public prep function first rejects work if `IOAT_CHAN_DOWN` is set.
- Memcpy preparation computes how many descriptors are needed from `xfercap_log`, reserves ring space with `ioat_check_space_lock()`, fills copy descriptors chunk-by-chunk, and sets interrupt/fence/completion bits on the final descriptor.
- XOR/PQ preparation may allocate an extra completion null descriptor because RAID-engine completion writes can pass legacy-engine writes on some hardware.
- XOR uses base plus optional extended descriptors when source count exceeds five.
- PQ uses base plus optional extended descriptors when source count and continuation flags exceed inline capacity; 16-source PQ allocates a SED and points `sed_addr` at it.
- Validation forms clear the caller-provided result flags before submit because cleanup only sets failure bits.
- All prep functions return a `dma_async_tx_descriptor` while intentionally keeping `prep_lock` held; the lock is released later by `ioat_tx_submit_unlock()` in `dma.c`.

## Dependencies
- Depends on descriptor layouts/opcodes from `hw.h`, ring helpers and state from `dma.h`, and DMAengine continuation/PQ flag helpers from `../dmaengine.h`.
- Uses DMA pool allocation for SED resources via caches/pools created in `init.c`.

## Integration Points
- Feed directly into the IOAT runtime path in `dma.c` through shared ring entries and the custom `tx_submit` callback.
- Exported to DMAengine by `init.c` depending on device capability bits.
- Validation result handling integrates with cleanup/error logic in `dma.c`, which sets `SUM_CHECK_*` bits based on hardware writeback or channel errors.

## Risks
- Prep paths depend on exact descriptor count calculations; off-by-one mistakes can overwrite the ring or strand completion descriptors.
- Continuation and disabled-P/Q flag combinations are subtle, especially around implicit destination sources and source-count translation.
- Failure after partial SED allocation can leave the caller with `NULL` while some ring state has been reserved under lock, so submit/unwind assumptions matter.
- `MAX_SCF` bounds PQ XOR convenience wrappers; callers exceeding 256 sources are rejected.

## Test/Build Signals
- This file is exercised indirectly by the self-tests in `init.c` and by any runtime DMAengine client using memcpy/XOR/PQ operations.
- Build success requires tight agreement with descriptor unions and opcodes from `hw.h`/`dma.h`.
- Practical runtime signals include correct callback delivery, correct parity/validation result bits, and absence of IOAT channel errors during prepared transactions.
