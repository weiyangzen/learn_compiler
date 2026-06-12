# Research: sources/linux/drivers/s390/cio/chsc_sch.c

## Purpose
Implements the CHSC subchannel driver and `/dev/chsc` misc interface. It lets userspace issue CHSC commands either through dedicated CHSC subchannels asynchronously or direct synchronous CHSC commands, and supports an on-close command hook.

## Important APIs/Data Structures
The driver uses `struct chsc_request` and `struct chsc_private` from `chsc_sch.h`. It registers a `css_driver` named `chsc_subchannel`, a `miscdevice` named `chsc`, debug features `chsc_msg` and `chsc_log`, and global on-close state protected by `on_close_mutex`. Main paths are `chsc_async()`, `chsc_ioctl_start()`, `chsc_ioctl_start_sync()`, and specific information ioctls such as channel-path, CU, SCH-CU, config info, component list, CPD, and DCAL.

## Control Flow
Module init registers debug logs, ISC, CSS driver, and misc device. Probe enables CHSC subchannels and stores private request state. `CHSC_START` copies a page from userspace, starts the command on a free CHSC subchannel, waits for completion if asynchronous, examines the IRB, and copies the page back. Interrupts copy the per-CPU IRB into the active request, update the SCHIB, complete the request, and drop the device reference. Release executes any configured on-close CHSC command.

## Dependencies
Depends on CSS driver registration, CIO enable/disable/update helpers, low-level `chsc()`, s390 CHSC ioctl ABI structures, ISC registration, misc devices, uaccess, debug features, and IRQ stats.

## Integration Points
Exposes `/dev/chsc` to userspace tools that need channel subsystem information or dynamic I/O commands. Binds only to `SUBCHANNEL_TYPE_CHSC` on the CSS bus. Shares the low-level CIO interrupt and SCHIB update infrastructure with other subchannel drivers.

## Risks
Only one open is allowed through `chsc_ready_for_use`; races around global on-close state are serialized but still affect all users. User-provided pages are passed to CHSC after limited validation, so ABI layout and command filtering matter. `chsc_async()` must maintain device references correctly when scanning busy/free subchannels.

## Test/Build Signals
Build as the s390 CHSC subchannel module/driver. Runtime signals include `/dev/chsc` creation, binding to CHSC subchannels, successful ioctl round trips, completion on interrupt, safe behavior when no CHSC subchannel is available, and cleanup on module exit.
