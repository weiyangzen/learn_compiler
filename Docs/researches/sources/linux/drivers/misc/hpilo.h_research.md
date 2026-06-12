# Research: sources/linux/drivers/misc/hpilo.h

## Purpose
Defines HP iLO driver constants and hardware-shared data layouts for channel control blocks, FIFO queues, and packet descriptor bitfields.

## Important APIs/Data Structures
`struct ilo_hwinfo` tracks mapped MMIO, doorbell and shared RAM BARs, active CCB slots, PCI device, locks, and cdev. `struct ccb` mirrors the hardware channel control block. `struct ccb_data` is per-open channel state with software/hardware CCB copies, coherent DMA backing, wait queue, and sharing/exclusive flags. `struct fifo` describes a cacheline-aligned hardware-shared ring. Macros define channel counts, doorbell offsets, queue sizes, FIFO handle conversion, and descriptor masks.

## Control Flow
This header has no standalone execution. Its lock-order comment governs `hpilo.c`: `open_lock` then `alloc_lock` then `fifo_lock`, while lower-level locks can be taken independently.

## Dependencies
Requires Linux PCI, cdev, wait queue, spinlock, DMA, and I/O types through consumers. The structs are consumed directly by `hpilo.c`.

## Integration Points
The CCB and FIFO layouts are copied or shared with the iLO ASIC. The constants determine module parameter clamping, minor allocation, DMA layout, and doorbell indexing.

## Risks
Hardware layout compatibility is critical; changing sizes or field order breaks the ASIC ABI. The driver CCB uses unions to hold either virtual or physical addresses depending on software or hardware copy. FIFO bit masks must match enqueue/dequeue semantics or packet ownership can be corrupted.

## Test/Build Signals
Compile validates structure references from `hpilo.c`. Runtime validation is indirect: successful CCB setup, packet FIFO exchange, interrupt wakeups, and close/reset behavior show that the layouts match hardware.
