# Research: sources/linux/drivers/virt/vboxguest/vboxguest_core.h

## Purpose

`vboxguest_core.h` is the private interface between the VirtualBox guest Linux wrapper, the core state machine, and the request/HGCM utility code. It defines the main device/session state structures, ABI compatibility ioctl aliases, and function prototypes shared across the local vboxguest implementation.

## Important APIs/Data Structures

- `struct vbg_dev` stores device-wide state: PCI I/O and MMIO handles, host version/features, event/HGCM waitqueues, preallocated request buffers, mouse input state, memory balloon state, session capability/event trackers, heartbeat timer state, and miscdevice descriptors.
- `struct vbg_session` stores per-open state: HGCM client IDs, requested event filters, acquired and set capabilities, requestor flags, and waiter cancellation state.
- `struct vbg_mem_balloon` tracks VirtualBox-specific balloon work, preallocated request buffers, chunk count, maximum chunk count, and page arrays.
- `struct vbg_bit_usage_tracker` reference counts each bit in a 32-bit mask and stores the aggregate mask.
- Core APIs include `vbg_core_init()`, `vbg_core_exit()`, session open/close, ioctl dispatch, ISR handling, and mouse status updates.
- Utility APIs include `vbg_req_alloc()`, `vbg_req_free()`, `vbg_req_perform()`, and compat `vbg_hgcm_call32()`.

## Control Flow

The header does not execute logic, but it fixes ownership boundaries. `vboxguest_linux.c` allocates and populates a `struct vbg_dev`, calls `vbg_core_init()`, passes file operations through session APIs, and routes interrupts to `vbg_core_isr()`. `vboxguest_core.c` owns the fields protected by `session_mutex`, `event_spinlock`, and request-specific mutexes. `vboxguest_utils.c` consumes `struct vbg_dev` only to submit requests and coordinate HGCM completion.

## Dependencies

The header includes Linux input, interrupt, miscdevice, spinlock, waitqueue, workqueue, list, and kernel headers. It imports public VirtualBox user ABI definitions through `linux/vboxguest.h` and local VMMDev wire structures through `vmmdev.h`.

## Integration Points

- Shared by all three local vboxguest implementation files.
- Exposes `vbg_linux_mouse_event()` as a Linux-specific callback invoked from the common core ISR path.
- Embeds miscdevice descriptors so the Linux wrapper can register device nodes after core initialization.
- Encodes requestor flags in sessions, tying inode credential checks in the wrapper to VMMDev request validation in the core.

## Risks

- Locking comments in the structure fields are part of the contract. Misusing `session_mutex`, `event_spinlock`, or `cancel_req_mutex` can corrupt capability/event reference counts or race HGCM cancellation.
- ABI compatibility aliases for historical ioctl numbers must not be removed casually because user space may depend on them.
- Preallocated request pointers are assumed available in interrupt, timer, workqueue, and cancellation paths; init and teardown must keep their lifetime aligned with those users.

## Test/Build Signals

Compilation validates that all local prototypes match their definitions and that VMMDev structure types are visible. Runtime confidence comes from exercising open/close on both misc devices, ioctl paths that alter session state, IRQ event delivery, heartbeat setup/teardown, and mouse input enable/disable.
