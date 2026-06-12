# Research: sources/linux/sound/pci/ctxfi/ctvmem.h

## Purpose
This header defines the ctxfi device virtual memory manager interface.

## Important APIs and Data Structures
It defines page table and page-size constants: `CT_PTP_NUM`, `CT_PAGE_SIZE`, `CT_PAGE_SHIFT`, `CT_PAGE_MASK`, and `CT_PAGE_ALIGN`. `struct ct_vm_block` records logical address ranges. `struct ct_vm` stores page table buffers, free/used lists, a mutex, and map/unmap/page-table-physical callbacks. Public functions are `ct_vm_create()` and `ct_vm_destroy()`.

## Control Flow
The header declares the lifecycle and callback contract. Callers create a VM, use the callback members to map/unmap PCM buffers, query page-table physical addresses, and destroy the VM after hardware is idle.

## Dependencies
It includes Linux mutex/list/PCI headers and ALSA memory allocation declarations.

## Integration Points
`ctvmem.c` implements the API. Hardware initialization consumes `get_ptp_phys()` results to program transport page table registers.

## Risks
The API exposes mutable callback pointers and lists inside `struct ct_vm`; callers should treat them as owned by the VM implementation. `CT_PAGE_MASK` uses `PAGE_SIZE` rather than `CT_PAGE_SIZE`, which is equivalent only when both remain 4096.

## Test and Build Signals
Compilation validates constants and callback signatures. Runtime signal is successful DMA through mapped PCM SG buffers.
