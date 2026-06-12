# Research: sources/linux/drivers/gpu/drm/lima/lima_mmu.h

## Purpose
This header declares Mali MMU IP lifecycle and runtime VM-control helpers for Lima.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and `struct lima_vm`. Public functions cover resume, suspend, init, fini, TLB flush, VM switch, and page-fault resume.

## Control Flow
The implementation handles MMU IRQs, sends hardware commands, switches page directories to task VMs or empty VMs, flushes TLBs, and resumes after page fault handling.

## Dependencies
It depends on Lima IP objects, VM objects, and MMU register definitions in implementation files.

## Integration Points
`lima_device.c` initializes GP and PP MMU IPs and attaches them to scheduler pipes. Scheduler and task code use VM switch and TLB flush around submissions.

## Risks
Incorrect VM switching can cause GPU faults or memory corruption. Page fault IRQ paths must coordinate with scheduler error handling, and broadcast MMU support is Mali-450-specific.

## Test/Build Signals
Build validates declarations. Runtime signals include successful BO mapping, task execution without unexpected page faults, and controlled fault recovery.
