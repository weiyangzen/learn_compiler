# Research: sources/linux/include/linux/soc/ixp4xx/qmgr.h

## Purpose
Exposes the IXP4xx Queue Manager API used by networking and NPE code to allocate hardware queues, push/pop entries, query status, and configure queue interrupts.

## Important APIs/Data Structures
Constants define 64 queues, queue length units, status bits, watermarks, and IRQ sources. `struct qmgr_regs` maps queue access, status, IRQ, and SRAM areas. APIs include entry put/get, status helpers, queue release, IRQ setup/enable/disable, and queue request helpers. `qmgr_queue_descs` tracks queue ownership text.

## Control Flow
A client requests a queue with length and watermark parameters, pushes and pops 32-bit entries, polls or handles status/interrupts, then releases the queue.

## Dependencies
Depends on queue-manager hardware initialization, IRQ handling, and 32-bit queue entry semantics.

## Integration Points
IXP4xx NPE, Ethernet, and packet engines use queues as CPU-to-hardware data/control paths.

## Risks
Queue IDs are global resources; double allocation or stale release can corrupt another client. Bad watermarks can increase latency or interrupt load. Overflow/underflow means packet loss or logic bugs.

## Test/Build Signals
Build signals are queue-manager users compiling. Runtime signals include allocation success, FIFO ordering, expected watermark IRQs, and no overflow/underflow under traffic.
