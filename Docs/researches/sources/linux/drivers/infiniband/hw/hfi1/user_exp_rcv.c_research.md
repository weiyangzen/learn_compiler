# Research: sources/linux/drivers/infiniband/hw/hfi1/user_exp_rcv.c

## Purpose

`user_exp_rcv.c` manages user expected-receive buffer registration for HFI1. It pins user pages, groups physically contiguous pages into hardware-supported TID entries, programs receive-array entries, tracks mappings with MMU interval notifiers, reports invalidations to user space, and clears receive-array entries on explicit unmap or file close.

## Important APIs/Data Structures

- Public entry points are `hfi1_user_exp_rcv_init()`, `hfi1_user_exp_rcv_free()`, `hfi1_user_exp_rcv_setup()`, `hfi1_user_exp_rcv_clear()`, and `hfi1_user_exp_rcv_invalid()`.
- `struct tid_user_buf` describes an in-progress user buffer registration: notifier, cover mutex, virtual address, length, page array, and page sets.
- `struct tid_pageset` records contiguous page chunks as `(idx, count)`.
- `struct tid_rb_node` records a programmed receive-array entry, DMA address, page list, owning group, notifier, and invalidation state.
- `fd->entry_to_rb`, `fd->invalid_tids`, `fd->tid_used`, `fd->tid_limit`, `fd->tid_n_pinned`, and context TID group lists are the key accounting state.

## Control Flow

Initialization allocates `entry_to_rb` for the expected receive count and, when user TID unmap is not available, allocates `invalid_tids` and enables MMU notifier use. It then computes the per-file TID limit, splitting entries across subcontexts when TID caching is active.

Setup validates page alignment and nonzero length, allocates a flexible `tid_user_buf`, optionally inserts a cover notifier, pins pages through `hfi1_acquire_user_pages()`, and calls `find_phys_blocks()` to reduce pinned pages into hardware-sized page sets. It reserves TID capacity under `fd->tid_lock`, allocates a user-returned TID list, and under `uctxt->exp_mutex` programs complete groups first, then partially used groups. `program_rcvarray()` finds unused group slots, calls `set_rcvarray_entry()`, fills unused write-combining slots, updates group maps, and returns packed TID descriptors. After programming, setup unpins uncovered pages, checks whether the cover notifier saw an unmap race, copies TIDs to user space, and cleans up.

Clear copies the user TID list, unprograms each entry under the expected receive mutex, removes MMU notifiers, clears hardware entries, unmaps DMA, unpins pages, updates group lists, and decrements `tid_used`. Invalid reads pending invalidation records into a temporary buffer, clears the user event bit, and copies the invalid TID list to user space.

## Dependencies

The file includes `mmu_rb.h`, `user_exp_rcv.h`, and `trace.h`. It depends on page pin helpers from `user_pages.c`, receive-array helpers such as `hfi1_put_tid()`, `rcv_array_wc_fill()`, `create_tid()`, and `EXP_TID_GET()`, DMA mapping APIs, MMU interval notifier APIs, TID group list helpers, user-copy APIs, and HFI1 event bits.

## Integration Points

User file operations call setup/clear/invalid through ioctl-style TID operations. User SDMA expected sends consume TID descriptors generated here. Hardware receive-array programming integrates with expected receive resources in `struct hfi1_ctxtdata`. Tracepoints in `trace_tid.h` record registration, unregistration, and invalidation. Page pin accounting integrates with `hfi1_can_pin_pages()` and `hfi1_release_user_pages()`.

## Risks

This file is sensitive to races among user unmap, setup, clear, and close. The cover notifier guards setup against an unmap that happens after pinning but before TIDs are returned; individual node notifiers handle later unmaps. Accounting must keep `tid_used`, group `used/map`, `entry_to_rb`, pinned pages, DMA mappings, and notifier lifetime synchronized across partial failures. Error unwinds are complex because some pages may be pinned but not mapped and some TIDs may be programmed before a later copy-to-user failure.

## Test/Build Signals

Runtime tests should cover full and partial registration, insufficient TID resources, physically contiguous and fragmented user buffers, copy-to-user failures, explicit clear, process close cleanup, mmap/munmap invalidation, subcontext limits, and invalidation event delivery. Build signals include successful compilation with current MMU notifier and DMA APIs and tracepoint prototypes.
