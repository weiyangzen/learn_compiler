# Research: sources/linux/drivers/scsi/aacraid/commctrl.c

## Purpose
`commctrl.c` implements the management ioctl/control path for the AAC RAID driver. It lets privileged user-space tools send FIBs and raw SCSI requests, subscribe to adapter-initiated FIB events, query revision/PCI/HBA information, and request adapter resets.

## Important APIs/Data Structures
The main exported entry point is `aac_do_ioctl()`, which serializes ioctl handling on `dev->ioctl_mutex`, rejects commands after adapter shutdown, gives HBA/container ioctls in `aac_dev_ioctl()` first chance, and dispatches the remaining management ioctls.

Important helpers are `ioctl_send_fib()`, `open_getadapter_fib()`, `next_getadapter_fib()`, `aac_close_fib_context()`, `close_getadapter_fib()`, `check_revision()`, `aac_send_raw_srb()`, `aac_get_pci_info()`, `aac_get_hba_info()`, and `aac_send_reset_adapter()`. ABI structures include `struct fib_ioctl`, `struct compat_fib_ioctl`, `struct aac_fib_context`, `struct user_aac_srb`, `struct aac_srb_reply`, `struct aac_hba_cmd_req`, `struct aac_hba_resp`, `struct aac_pci_info`, `struct aac_hba_info`, and `struct aac_reset_iop`.

## Control Flow
`ioctl_send_fib()` allocates a FIB, copies the user FIB header, validates the requested payload size, optionally substitutes a larger coherent DMA FIB for large requests, copies the full payload, sends it with `aac_fib_send()`, completes it, and copies the response back. The special `TakeABreakPt` command triggers an adapter interrupt without sending a normal FIB.

Adapter event delivery is context-based. `open_getadapter_fib()` allocates an `aac_fib_context`, assigns a unique 32-bit handle, initializes its completion and list, and links it into `dev->fib_list`. `next_getadapter_fib()` validates the handle, returns the next queued adapter FIB copy if available, restarts the AIF thread defensively if needed, or waits on the context completion when requested. `close_getadapter_fib()` finds the context by handle and `aac_close_fib_context()` frees pending copied FIBs and removes the context.

`aac_send_raw_srb()` is the most complex ioctl. It requires `CAP_SYS_ADMIN`, copies a user SRB, validates SG count and FIB size, determines DMA direction from SRB flags, allocates kernel buffers for each user SG segment, copies outbound data, maps the buffers for DMA, and sends either native HBA IU or legacy SRB FIBs depending on `dev->hba_map`. After firmware completion it copies inbound data and an SRB-style reply back to user space, then frees buffers and the FIB.

`aac_send_reset_adapter()` copies a reset type, marks the adapter shutdown path, drops `ioctl_mutex` around `aac_reset_adapter()`, and reacquires it before returning. This avoids holding the ioctl serialization mutex through a long reset operation.

## Dependencies
The file depends on Linux user-copy APIs, capability checks, compat syscall helpers, DMA mapping, PCI metadata, kernel threads/completions/lists/spinlocks, and the FIB transport APIs from `aacraid.h`. It also depends on container ioctl handling in `aachba.c` through `aac_dev_ioctl()` and on reset support through `aac_reset_adapter()`.

Firmware/user ABIs are central dependencies: raw FIB payloads, SRB 32/64-bit SG maps, native HBA request/response layouts, legacy management ioctl values, and the driver version string/build number.

## Integration Points
`aac_do_ioctl()` is called by the driver character-device or host ioctl layer. It delegates logical disk ioctls to `aac_dev_ioctl()` and handles generic management operations itself. The AIF context list integrates with the adapter command thread, which queues adapter-initiated FIB copies into each open context and completes waiters. Raw SRB routing shares `dev->hba_map` with `aachba.c` discovery and native HBA command completion semantics.

The reset ioctl integrates with adapter shutdown state in `struct aac_dev`; once `adapter_shutdown` is set, later ioctls return `-EACCES`. The PCI/HBA info ioctls expose `struct pci_dev`, `struct aac_dev`, and adapter capability metadata to user space.

## Risks
This file has a large user-kernel attack surface. Size validation, SG count validation, pointer conversion, and copy error handling are critical. `aac_send_raw_srb()` uses per-segment kernel bounce buffers and DMA mappings; missing unmap handling or cleanup mistakes can leak memory or leave stale DMA mappings. Native-HBA raw SRB handling converts HBA responses into SRB replies, so mismatched semantics can confuse management tools.

The AIF context close path searches without taking `fib_lock` until just before removal, while `next_getadapter_fib()` validates under the lock; concurrency around close, event delivery, and waiter completion must remain consistent. Restarting the AIF thread from `next_getadapter_fib()` is intentionally defensive but risky if the adapter is resetting or partially initialized. `ioctl_send_fib()` can temporarily replace `fibptr->hw_fib_va`; cleanup must restore the original FIB before freeing.

## Test/Build Signals
Build signals include clean compilation for native and compat ioctl paths, available `CAP_SYS_ADMIN`, DMA mapping, kthread, completion, and user-copy APIs, and no pointer-size warnings in compat handling.

Runtime tests should cover `FSACTL_SENDFIB` and large FIB sizing, open/get-next/close adapter FIB event contexts with wait and non-wait modes, invalid context handles, raw SRB with 32-bit and 64-bit SG maps, native-HBA raw SRB replies, permission denial for unprivileged raw SRB, PCI/HBA info ioctls, reset ioctl behavior, and cleanup after copy/mapping failures.
