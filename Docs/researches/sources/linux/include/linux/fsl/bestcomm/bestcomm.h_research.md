# Research: sources/linux/include/linux/fsl/bestcomm/bestcomm.h

## Purpose
`bestcomm.h` exposes the public BestComm task and buffer descriptor API for MPC52xx DMA-like engine users.

## Important APIs/Data Structures
`struct bcom_bd` is a variable-sized descriptor with status and payload data. `struct bcom_task` records task number, flags, IRQ, descriptor ring, physical address, cookies, producer/consumer indexes, descriptor count/size, and private data. APIs include `bcom_enable()`, `bcom_disable()`, `bcom_get_task_irq()`, queue empty/full checks, `bcom_get_bd()`, `bcom_buffer_done()`, `bcom_prepare_next_buffer()`, `bcom_submit_next_buffer()`, and `bcom_retrieve_buffer()`.

## Control Flow
Drivers prepare the next descriptor, attach a cookie, memory-barrier descriptor contents, mark it ready, optionally enable the task, then retrieve completed buffers from the output index.

## Dependencies
The header relies on kernel `u32`, `phys_addr_t`, memory barriers, and task-specific descriptor layouts.

## Integration Points
BestComm ATA, FEC, generic BD, and engine-private layers all use this core queue abstraction.

## Risks
`bcom_bd` is variable-sized; direct array indexing is unsafe. Producer/consumer indexes and `BCOM_BD_READY` ownership must be handled precisely to avoid DMA races.

## Test/Build Signals
Build all BestComm task users. Runtime signals include descriptor ring wraparound, full/empty detection, IRQ delivery, cookie recovery, and DMA completion status.
