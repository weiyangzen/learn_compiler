# Research: sources/linux/drivers/xen/mcelog.c

## Purpose
This file provides Xen dom0 machine-check logging through `/dev/mcelog`. It receives Xen MCA VIRQ notifications, fetches machine-check records from the hypervisor, converts them into Linux `struct xen_mce` records, and exposes them to userspace.

## Important APIs and Data Structures
Global `xen_mcelog` stores the fixed-size log buffer. `g_mi` holds fetched `struct mc_info`, and `g_physinfo` maps APIC IDs to physical CPU metadata. Character-device operations implement open/release exclusivity, full-buffer reads, poll, and admin ioctls for record length, log length, and flags. `xen_mce_work_fn()` handles queued MCA data.

## Control Flow
Device init runs only in the initial domain, registers `/dev/mcelog`, queries physical CPU information with `XEN_MC_physcpuinfo`, and binds `VIRQ_MCA`. The VIRQ handler schedules work. The worker fetches urgent then nonurgent MCA queues, converts global and bank records, acknowledges fetched records, appends entries to `xen_mcelog`, and wakes pollers. Reads copy all current records to userspace and clear the buffer.

## Dependencies
The file depends on Xen MCA hypercalls, Xen VIRQ binding, Xen event IRQ helpers, Linux miscdevice registration, wait queues, poll, capability checks, and x86 machine-check metadata structures exposed through Xen headers.

## Integration Points
`events_base.c` provides `bind_virq_to_irqhandler()` for `VIRQ_MCA`. Userspace mcelog-compatible tools consume `/dev/mcelog`. The hypervisor supplies physical CPU and MCA queue data.

## Risks
The log drops new records when full and sets an overflow flag. Reads require offset zero and a buffer large enough for the whole Xen MCE log. CPU/APIC matching must succeed for conversion. Only `CAP_SYS_ADMIN` can use ioctls. Init failure after misc registration must deregister the device.

## Test and Build Signals
Build signals include Xen MCA interface definitions and event support. Runtime signals include `/dev/mcelog registered by Xen`, successful `VIRQ_MCA` binding, poll waking after injected or real MCA records, correct ioctl responses, overflow flag behavior under buffer pressure, and no registration outside dom0.
