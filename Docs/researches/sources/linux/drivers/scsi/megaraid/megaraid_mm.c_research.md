# Research: sources/linux/drivers/scsi/megaraid/megaraid_mm.c

## Purpose

`megaraid_mm.c` implements the MegaRAID common management module. It registers `/dev/megadev0` as a privileged misc device, accepts legacy MIMD ioctl packets, handles simple driver-level queries, converts firmware-management requests into internal `uioc_t` packets, dispatches them to registered low-level drivers such as `megaraid_mbox.c`, waits for completion or timeout, copies results back to userspace, and manages per-adapter ioctl/DMA resources.

## Important APIs/Data Structures

- Exported symbols: `mraid_mm_register_adp`, `mraid_mm_unregister_adp`, and `mraid_mm_adapter_app_handle`.
- `lsi_fops` defines the misc-device file operations: open, unlocked ioctl, compat ioctl via `compat_ptr_ioctl`, owner, and no-op seek.
- `megaraid_mm_dev` registers the misc device named `megadev0`.
- Global state includes `adapters_count_g`, `adapters_list_g`, `wait_q`, `drvr_ver`, and `mraid_mm_mutex`.
- `mimd_t` from `megaraid_mm.h` is the only accepted user packet format in this implementation; the extended `uioc_t` signature is detected but rejected.
- `uioc_t` from `megaraid_ioctl.h` is the kernel-side command packet used after conversion.
- `mraid_mmadp_t` tracks each registered low-level driver adapter and owns KIOC pools, mailbox buffers, passthrough DMA pool, data DMA pools, and the low-level `issue_uioc` callback.
- `mm_dmapool_t` manages one preallocated DMA buffer per size class plus optional runtime fallback allocations.

## Control Flow

Module and registration flow:

1. `mraid_mm_init` registers the misc device, initializes the global waitqueue, and initializes the adapter list.
2. Low-level drivers call `mraid_mm_register_adp` with a `mraid_mmadp_t`.
3. Registration validates `DRVRTYPE_MBOX`, allocates a private adapter record, allocates KIOC and mailbox arrays, creates a passthrough DMA pool, allocates per-KIOC passthrough packets, creates data DMA pools, links the adapter into the global list, and increments the adapter count.
4. Low-level drivers call `mraid_mm_unregister_adp` by unique ID to remove the adapter and free resources.

Ioctl flow:

1. `mraid_mm_open` only allows callers with `CAP_SYS_ADMIN`.
2. `mraid_mm_unlocked_ioctl` serializes ioctl handling with `mraid_mm_mutex`.
3. `mraid_mm_ioctl` validates the command type, copies the initial signature, detects old versus extended format, rejects the new extended format, and calls `handle_drvrcmd`.
4. `handle_drvrcmd` handles old `0x82` driver commands for driver version and number of adapters locally.
5. For low-level commands, `mraid_mm_get_adapter` resolves the adapter number encoded in the old packet.
6. `mraid_mm_alloc_kioc` waits on a semaphore for a free `uioc_t`, removes it from the KIOC pool, clears command buffers, and resets per-command fields.
7. `mimd_to_kioc` converts old `0x82`, `0x81`, or `0x80` packets into `uioc_t`, attaches a suitable DMA buffer, copies user write data, and prepares mailbox or passthrough DMA addresses.
8. `lld_ioctl` invokes the registered low-level `issue_uioc` callback, arms a timeout timer when configured, and waits on `wait_q` for `kioc->status` to change from `-ENODATA`.
9. The low-level driver calls `ioctl_done`, which wakes the waiter or frees a previously timed-out KIOC.
10. `kioc_to_mimd` copies adapter info, passthrough SCSI status, data buffer contents, and mailbox status back to the old user packet.
11. `mraid_mm_dealloc_kioc` returns the DMA buffer and KIOC to their pools and releases the semaphore.

Timeout and resource flow:

1. `lld_timedout` sets `kioc->status` to `-ETIME`, marks `kioc->timedout`, and wakes `wait_q`.
2. `lld_ioctl` marks the adapter non-quiescent on timeout, which blocks future ioctls to that controller.
3. A late `ioctl_done` sees `timedout`, locates the adapter by `kioc->adapno`, and deallocates the KIOC because no caller is waiting.
4. DMA buffer attachment first tries one preallocated pool buffer from the smallest adequate pool and falls back to an extra pool allocation when all adequate preallocated buffers are in use.

## Dependencies

- Includes `megaraid_mm.h`, which provides `mimd_t`, module constants, kernel includes, and common MegaRAID ioctl definitions.
- Depends on low-level drivers registering a valid `issue_uioc` callback and calling `kioc->done` exactly once for issued commands.
- Uses Linux misc device, file operations, capability checks, user-copy APIs, mutexes, semaphores, spinlocks, timers, waitqueues, DMA pools, and linked lists.
- Depends on `mbox_defs.h` packet structures for mailbox and passthrough conversion.
- The mailbox driver in this work item is the primary low-level client through `megaraid_cmm_register`.

## Integration Points

- Userspace integration: exposes `/dev/megadev0` and old MIMD ioctl commands to privileged management applications.
- Low-level driver integration: registration API gives each adapter a handle, callback, timeout, and resource pool; dispatch calls `adp->issue_uioc(adp->drvr_data, kioc, IOCTL_ISSUE)`.
- Mailbox firmware integration is indirect: `mimd_to_kioc` prepares `mbox64_t` and `mraid_passthru_t` buffers that the low-level driver posts to firmware.
- Sysfs integration is indirect through `mraid_mm_adapter_app_handle`, which the mailbox driver uses to report application handles.
- Build integration is through `CONFIG_MEGARAID_MM` and exported symbols consumed by `megaraid_mbox.o`.

## Risks

- The code detects the newer extended ioctl signature but rejects it, so old MIMD format remains mandatory despite comments encouraging new applications to use `uioc_t`.
- `mraid_mm_ioctl` serializes all ioctls globally with one mutex, simplifying state but limiting parallel management throughput across adapters.
- Global adapter list and count are accessed without an explicit global list lock in several paths; serialization appears to rely on module/probe/ioctl ordering and the ioctl mutex, but registration/unregistration concurrency deserves scrutiny.
- Timeout handling intentionally leaves low-level resources with the driver until late completion. Any low-level driver that never completes a timed-out command can leak or permanently quiesce management for that adapter.
- `mraid_mm_attach_buf` uses `GFP_ATOMIC` while holding a spinlock for runtime pool allocation; this avoids sleeping but can fail under pressure.
- Data-copy length checks differ by command type. Passthrough write checks `dataxferlen <= xferlen`, while non-passthrough copies use `kioc->xferlen` directly.
- Adapter lookup is by ordinal position in `adapters_list_g`; removal changes ordinal handles for later adapters, so userspace must refresh handles after topology changes.
- The `quiescent` flag is inverted from the plain-English meaning in some messages: `1` means commands can be accepted, `0` blocks them after errors.

## Test/Build Signals

- Build signals: `CONFIG_MEGARAID_MM` should build `megaraid_mm.o`, export symbols, and support linkage from `megaraid_mbox.o`.
- Device signals: module load logs version text and registers `/dev/megadev0`; module unload deregisters it.
- Permission signals: non-`CAP_SYS_ADMIN` opens return `-EACCES`.
- Driver-command signals: old ioctl opcode `0x82` with `MEGAIOC_QDRVRVER` returns `0x02200207`; `MEGAIOC_QNADAP` returns the registered adapter count; `MEGAIOC_QADAPINFO` returns converted controller info.
- Firmware-command signals: old `0x80` and `0x81` mailbox commands allocate DMA buffers, dispatch to the low-level driver, wait for completion, and copy data/status back.
- Timeout signals: a non-completing low-level command returns `-ETIME`, marks the adapter unable to accept future management commands, and frees KIOC resources only on late completion.
- Resource signals: register/unregister cycles should not leak KIOC arrays, mailbox arrays, passthrough DMA packets, or data DMA pools.
