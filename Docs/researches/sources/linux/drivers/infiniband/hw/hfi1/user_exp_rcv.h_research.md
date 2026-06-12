# Research: sources/linux/drivers/infiniband/hw/hfi1/user_exp_rcv.h

## Purpose

`user_exp_rcv.h` declares the user expected-receive data structures and public API used by HFI1 file operations, user SDMA, and expected receive implementation code. It describes how user buffers and programmed TID receive-array entries are represented while preserving page and MMU notifier lifetime state.

## Important APIs/Data Structures

- `struct tid_pageset` stores a physically contiguous chunk of pinned user pages with a page-array index and count.
- `struct tid_user_buf` represents a user buffer during setup. It includes an `mmu_interval_notifier`, a `cover_mutex`, the original virtual address/length, page count, page pointer array, number of page sets, and flexible `psets[]`.
- `struct tid_rb_node` represents a programmed receive-array entry. It stores the notifier, owning file, invalidation mutex, physical address, TID group, receive-array entry, DMA address, freed flag, page count, and flexible page array.
- `num_user_pages()` computes the number of pages covered by an address/length range.
- Public functions initialize, free, set up, clear, and query invalid expected receive TIDs.
- `mm_from_tid_node()` returns the notifier-owned `mm_struct`.

## Control Flow

The header only declares interfaces and inline helpers. Callers use `hfi1_user_exp_rcv_init()` when a user context is configured, `hfi1_user_exp_rcv_setup()` to pin and program user receive buffers, `hfi1_user_exp_rcv_clear()` to unprogram TIDs supplied by user space, `hfi1_user_exp_rcv_invalid()` to retrieve invalidations caused by MMU notifications, and `hfi1_user_exp_rcv_free()` during file/context teardown.

`num_user_pages()` normalizes the start and end addresses to page boundaries and returns the inclusive page count. It assumes a nonzero length; the implementation rejects zero-length setup before relying on it.

## Dependencies

The header includes `hfi.h` and `exp_rcv.h`, and depends on Linux MMU interval notifier types, mutexes, DMA address types, HFI1 file/context structures, and expected receive `struct tid_group`. It is consumed by `user_exp_rcv.c` and `user_sdma.h`.

## Integration Points

The expected receive implementation owns the concrete behavior behind these declarations. User SDMA includes this header because expected-mode SDMA requests use TID descriptors that correspond to these receive mappings. File/context teardown uses these structures to remove hardware TIDs and release pinned pages safely.

## Risks

The flexible array members mean allocation size must match `npages` or expected-count limits exactly. `tid_rb_node` combines notifier lifetime, DMA mapping lifetime, and group accounting, so misuse outside the implementation can produce stale hardware mappings or page-pin leaks. `num_user_pages()` can overflow if passed unchecked address/length values; current callers validate meaningful inputs before allocation.

## Test/Build Signals

Build validation is successful inclusion from both expected receive and user SDMA code. Runtime signals come from the `.c` implementation: correct setup/clear behavior, notifier invalidation delivery, and no leaked page pins or receive-array entries. There are no standalone tests for this header.
