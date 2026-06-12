# Research: sources/linux/drivers/infiniband/hw/hfi1/file_ops.c

## Purpose

`file_ops.c` implements the user-space character-device interface for an HFI1 unit. It backs `/dev/hfi1_<unit>` with `open`, `close`, `ioctl`, `poll`, `mmap`, and `write_iter` operations so PSM/user libraries can allocate receive/send contexts, map device and driver memory, submit user SDMA work, manage expected receive TIDs, and receive asynchronous link or urgent-packet events.

## Important APIs and Data Structures

- `hfi1_file_ops` wires the Linux `file_operations` entry points to this file's handlers.
- `hfi1_filedata` is per-open state allocated by `hfi1_file_open()`: it links the device, user context, subcontext index, SRCU-protected SDMA packet queue, completion queue, expected receive accounting, invalid-TID list, and CPU affinity.
- `hfi1_ctxtdata` is the receive/send context bound by `HFI1_IOCTL_ASSIGN_CTXT`; this file consumes fields such as `sc`, `wait`, `event_flags`, `egrbufs`, shared-subcontext buffers, `jkey`, `flags`, and `in_use_ctxts`.
- `enum mmap_types` and the `HFI1_MMAP_TOKEN*` macros encode mmap selectors in `vm_pgoff`. Tokens contain magic, map type, context, subcontext, and page offset.
- Public integration points exported here are `hfi1_set_uevent_bits()`, `hfi1_device_create()`, and `hfi1_device_remove()`.

## Control Flow

Open validates that the device is present and MMIO is mapped, increments `dd->user_refcount`, allocates `hfi1_filedata`, initializes locks/SRCU, and stores it in `file->private_data`.

`HFI1_IOCTL_ASSIGN_CTXT` is the main setup path. `assign_ctxt()` copies `hfi1_user_info`, checks the user ABI major version and shared-subcontext count, then serializes context discovery/allocation with `hfi1_mutex`. It either attaches to a matching shared base context via `find_sub_ctxt()` and `complete_subctxt()`, or allocates a new base context via `allocate_ctxt()` and `setup_base_ctxt()`. Base setup allocates PIO send context, receive header queue, eager buffers, optional subcontext vmalloc areas, receive groups, user SDMA queues, expected receive state, and finally enables receive control bits in `user_init()`.

Other ioctls return context/base information, update send credits, manage expected receive TIDs, change poll mode, acknowledge event bits, set a partition key, reset a halted send context, or disable/re-enable receive. The expected-receive wrappers validate ioctl sizes, copy `hfi1_tid_info` from userspace, call `hfi1_user_exp_rcv_*()`, and copy updated counts back.

`hfi1_file_mmap()` validates the mmap token and shared mapping, selects a memory target, checks the requested length, applies VMA flags/protection, then maps MMIO, DMA-coherent memory, kernel virtual memory, or vmalloc-backed user pages. `vma_fault()` services faulted vmalloc-backed mappings by translating `vm_pgoff` to a page.

`poll()` chooses urgent or any-receive mode. Urgent polling watches `urgent` versus `urgent_poll`; receive polling tests `hdrqempty()`, marks the context waiting, and enables interrupt-available notification.

Close drains user SDMA queues, releases CPU affinity, frees expected receive state, drops the context reference, clears event bits and subcontext usage, disables receive/send hardware when the last subcontext exits, clears JKEY/PKEY state, frees receive groups, deallocates the context, drops `user_refcount`, tears down SRCU, and frees `hfi1_filedata`.

## Dependencies

This file depends on Linux char-device, mmap, poll, SRCU, user-copy, DMA-mapping, and vmalloc APIs. It depends heavily on HFI1 internals from `hfi.h`, `pio.h`, `device.h`, `common.h`, `mmu_rb.h`, `user_sdma.h`, `user_exp_rcv.h`, and `aspm.h`. Hardware-facing helpers include `hfi1_rcvctrl()`, `sc_alloc()/sc_enable()/sc_disable()/sc_restart()`, `hfi1_put_tid()` indirectly via expected receive code, PKEY/JKEY setters, and credit-return helpers.

## Integration Points

- `init.c` calls `hfi1_device_create()` after probe and `hfi1_device_remove()` during remove/error cleanup.
- `intr.c` calls `hfi1_set_uevent_bits()` for link-down notification and wakes contexts through `handle_user_interrupt()`.
- User SDMA and expected receive modules populate and consume `hfi1_filedata` queues and TID state.
- Userspace learns all mmap cookies through `HFI1_IOCTL_USER_INFO`, then passes those cookies back to `mmap()`.
- Shared context semantics are tied to UUID, JKEY, ABI version, subcontext id/count, and `dd->uctxt_lock`.

## Risks

- mmap token validation is the main guard before exposing device MMIO, DMA memory, and vmalloc-backed state; context/subcontext mismatches must stay strict.
- Shared subcontext setup has a two-phase dependency on the base context. Error paths must set `HFI1_CTXT_BASE_FAILED`, clear `HFI1_CTXT_BASE_UNINIT`, and wake waiters or subcontexts can hang.
- `ctxt_reset()` explicitly trusts userspace not to write the send context during reset; misuse can corrupt that user context.
- Close ordering is delicate because cleanup routines need `fdata->uctxt` until after SDMA and expected receive state are freed.
- PKEY setting rejects management keys and requires the key to exist in the port table; capability checks gate user PKEY enforcement.
- The SDMA write path uses SRCU to protect queue replacement/freeing and returns request counts, not bytes, which callers must understand.

## Test and Build Signals

- Compile coverage should include this file through the HFI1 driver build and catch ioctl/mmap prototype drift, token macro misuse, and kernel API changes in VMA flags or `write_iter`.
- Runtime signals include successful `/dev/hfi1_<unit>` creation, PSM context assignment, valid `HFI1_IOCTL_CTXT_INFO` and `HFI1_IOCTL_USER_INFO`, successful mmap of PIO/credit/header/eager/status/event regions, and clean close/removal with no outstanding `user_refcount`.
- Negative tests should exercise bad ABI size/version, invalid mmap magic/context/subcontext/type, write attempts to read-only mappings, expected receive copy faults, exhausted contexts, and shared subcontext failure cleanup.
