# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_doorbell.h

## Purpose
This header defines mthca doorbell offsets and architecture-dependent helpers for writing 64-bit doorbells and host doorbell records.

## Important APIs/Data Structures
- Doorbell offsets include RD, send, receive, CQ, and EQ doorbells.
- `MTHCA_DECLARE_DOORBELL_LOCK`, `MTHCA_INIT_DOORBELL_LOCK`, and `MTHCA_GET_DOORBELL_LOCK` abstract whether a lock is needed.
- `mthca_write64_raw()` and `mthca_write64()` issue 64-bit MMIO doorbells.
- `mthca_write_db_rec()` writes two-word host memory doorbell records with ordering appropriate to word size.

## Control Flow
On 64-bit builds, doorbells are written as atomic raw 64-bit writes and no lock is used. On 32-bit builds, `mthca_write64()` converts high/low words to big-endian and serializes two 32-bit MMIO writes with a spinlock. Doorbell-record writes use either a single 64-bit assignment or ordered two-word stores.

## Dependencies
- Includes Linux integer types and depends on `BITS_PER_LONG`.
- Uses MMIO raw write functions, endian conversion, spin locks, and memory barriers supplied by included kernel headers through users.

## Integration Points
- Included by `mthca_dev.h`, making doorbell helpers available to CQ, EQ, QP, and command paths.
- CQ and EQ code use `mthca_write64()` for notification, consumer-index, and disarm doorbells.
- QP send/receive paths outside this work item use the same offsets.

## Risks
- 32-bit systems require locking to prevent interleaved high/low doorbell writes.
- Ordering between descriptor writes, doorbell records, and MMIO doorbells is essential for hardware visibility.
- Raw 64-bit write assumptions depend on architecture support and PCI presence.

## Test/Build Signals
- Build signal is architecture-dependent compilation across 32-bit and 64-bit configurations.
- Runtime signals are ordered CQ/EQ/QP notifications without missed interrupts or corrupted doorbell records.
