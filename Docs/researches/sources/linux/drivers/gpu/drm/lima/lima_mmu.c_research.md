# Research: sources/linux/drivers/gpu/drm/lima/lima_mmu.c

## Purpose
This file implements Mali MMU initialization, IRQ handling, TLB flushing, VM switching, and page-fault recovery for Lima.

## Important APIs/Data Structures
`lima_mmu_send_command` writes an MMU command and polls a condition. The IRQ handler decodes page faults and read bus errors, masks/clears interrupts, and notifies the relevant scheduler pipe. Public APIs initialize/resume/fini MMU IPs, flush TLBs, switch VMs, and resume from page faults.

## Control Flow
Init skips the broadcast PP MMU, performs a DTE write test, registers a shared IRQ, hard-resets the MMU, enables fault/bus-error interrupts, points the DTE to `empty_vm`, and enables paging. VM switch stalls the MMU, writes the new page directory DMA address, zaps cache/TLB, and disables stall. Page fault resume hard-resets a fault-active MMU and restores the empty VM.

## Dependencies
It depends on Linux IRQ and polling helpers, `lima_device.h`, `lima_vm.h`, scheduler error callbacks, and MMU register constants.

## Integration Points
`lima_device.c` initializes GP/PP MMUs and attaches them to scheduler pipes. GEM/VM code provides page directories, while scheduler code uses VM switches before jobs and receives MMU error notifications.

## Risks
Wrong pipe selection for MMU IRQs would misattribute faults; the file maps `gpmmu` to GP and all others to PP. VM switch errors are logged by the macro but public functions do not propagate failures. Broadcast PP MMU is intentionally a no-op, so callers must understand that hardware path.

## Test/Build Signals
Build validates register and scheduler references. Runtime signals include successful DTE write test, paging enable, BO-backed jobs without faults, and controlled task failure on page faults.
