# Research: sources/linux/drivers/platform/goldfish/goldfish_pipe.c

## Purpose
This driver implements `/dev/goldfish_pipe`, a fast guest-to-QEMU communication channel for Goldfish Android Virtual Devices. It opens per-file pipe instances, pins userspace pages for zero-copy host transfers, and handles host wake events through a shared-memory/IRQ protocol.

## Important APIs/Data Structures
`struct goldfish_pipe_dev` represents the platform device, MMIO base, IRQ, miscdevice, pipe table, shared host buffers, and signalled-pipe list. `struct goldfish_pipe` represents one open pipe with ID, flags, command page, mutex, waitqueue, and pinned page scratch array. `struct goldfish_pipe_command` and `struct goldfish_pipe_dev_buffers` are shared with the host.

## Control Flow
Probe maps one MMIO page, reads/writes version registers, allocates shared buffers, registers a threaded IRQ, and creates the misc device. Open allocates a pipe and command page, assigns a pipe ID under the device lock, writes the command-buffer physical address to the host open buffer, and sends `PIPE_CMD_OPEN`. Read/write validate the user buffer, pin pages in chunks, populate physical buffer arrays, issue `PIPE_CMD_READ` or `PIPE_CMD_WRITE`, unpin pages, and block on host wake when the host returns `PIPE_ERROR_AGAIN` in blocking mode. IRQ handling pulls signalled pipe IDs/flags into a protected list, then the threaded handler updates flags and wakes waiters.

## Dependencies
The file depends on platform devices, MMIO access, miscdevice, wait queues, mutexes/spinlocks, threaded IRQs, page pinning, DMA/IOMEM-capable architecture support, and host protocol constants from `goldfish_pipe_qemu.h`.

## Integration Points
It binds ACPI ID `GFSH0003` and OF compatible `google,android-pipe`. Userspace opens `/dev/goldfish_pipe` and writes a service name followed by service-specific protocol data. The QEMU host side consumes the shared command and signal buffers.

## Risks
The protocol relies on physical addresses and host/guest agreement on command structures. Pipe IDs are table indexes protected by a spinlock; stale host signals are ignored if the pipe was closed. The release path sends close then frees command pages, so host behavior must respect the close command. Poll returns `-ERESTARTSYS` cast as a poll mask on command failure, which is unusual.

## Test/Build Signals
Runtime validation includes successful device version negotiation, misc device creation, pipe open/close against QEMU, blocking and nonblocking read/write behavior, poll readiness, and IRQ wakeups for read/write/close events.
