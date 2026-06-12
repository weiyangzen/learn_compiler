# Research: sources/linux/drivers/virt/acrn/ioeventfd.c

## Purpose
This file implements ACRN HSM ioeventfd support. It lets userspace register eventfds that are signaled when a VM performs matching MMIO or port-I/O writes, which is useful for virtio/vhost notification paths.

## Important APIs/Data Structures
Public APIs are `acrn_ioeventfd_init()`, `acrn_ioeventfd_config()`, and `acrn_ioeventfd_deinit()`. Internal `struct hsm_ioeventfd` stores list linkage, eventfd context, address, data match value, length, I/O type, and wildcard flag. The file uses `struct acrn_vm`, `struct acrn_ioreq_client`, and `struct acrn_ioeventfd` from ACRN headers.

## Control Flow
Init creates the VM's ioeventfd mutex/list and an ioreq client named with the VMID. Config dispatches to assign or deassign based on `ACRN_IOEVENTFD_FLAG_DEASSIGN`. Assign validates range overflow and allowed access length, gets an eventfd context from the fd, allocates an entry, determines MMIO versus PIO, sets data-match or wildcard semantics, locks the VM list, rejects conflicts with same eventfd/address/type and overlapping match semantics, registers the I/O range with the ioreq client, and appends the entry. Deassign gets the eventfd context, finds the first matching entry by eventfd, removes its ioreq range, shuts it down, and drops the context. The ioreq handler ignores reads, extracts write address/size/value, finds a matching entry under lock, and signals its eventfd.

## Dependencies
The file depends on Linux eventfd, ACRN ioreq client/range APIs, VM locking from `acrn_drv.h`, and ACRN request layout definitions.

## Integration Points
`hsm.c` invokes `acrn_ioeventfd_config()` for `ACRN_IOCTL_IOEVENTFD`. The ioeventfd client is one of the VM's I/O request clients and receives requests through the ACRN ioreq subsystem.

## Risks
Deassign matches only by eventfd context, not by address/data/length, so multiple registrations sharing one eventfd could remove the first one rather than a precise tuple. Range conflicts are narrower than full range-overlap detection because matching requires same address and type. Reads are acknowledged with zero, which is appropriate for notify registers but not a general emulation strategy.

## Test/Build Signals
Build validation comes from linkage into `acrn.o` and references from `hsm.c`. Runtime tests should register MMIO and PIO ioeventfds, cover wildcard and data-match modes, duplicate-conflict rejection, read ignore behavior, eventfd signaling on writes, deassign, and VM deinit cleanup.
