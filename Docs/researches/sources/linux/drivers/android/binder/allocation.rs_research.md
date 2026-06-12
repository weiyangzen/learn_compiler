# Research: sources/linux/drivers/android/binder/allocation.rs

## Purpose

This file encapsulates the Rust-side representation of Binder transaction buffer allocations. It bridges raw mapped buffer memory, embedded Binder object decoding, fd translation, and drop-time cleanup rules so higher-level Binder transaction code can treat an allocation as a structured resource instead of a raw region.

## Important APIs/Data Structures

- `AllocationInfo` stores transaction metadata tied to an allocation: offsets range, target node, oneway serialization node, zero-on-free flag, and the embedded `FileList`.
- `Allocation` is the main live-allocation handle. Key fields are `offset`, `size`, `ptr`, owning `process`, optional `allocation_info`, and `free_on_drop`.
- Core methods include `copy_into`, `read`, `write`, `fill_zero`, `keep_alive`, `translate_fds`, and `looper_need_return_on_free`.
- `NewAllocation` is a transactional wrapper whose destructor models failed-allocation semantics until `success()` is called.
- `AllocationView<'a>` creates a bounded view into the beginning of an allocation and offers `transfer_binder_object` plus `cleanup_object`.
- `BinderObject`, `BinderObjectRef`, and `BinderObject::read_from` model the serialized object union and provide validated typed access to Binder object variants.
- `TranslatedFds` and `FdsCloseOnFree` separate fd reservation from final installation/close-on-free commitment.

## Control Flow

- Allocation creation starts with `Allocation::new`, which records process ownership and buffer coordinates but defers metadata attachment.
- Read/write helpers enforce bounds through `size_check()` before delegating to `process.pages`, relying on the invariant that the underlying range remains allocated while the handle exists.
- Transaction builders progressively attach metadata using setters such as `set_info_offsets`, `set_info_target_node`, `info_add_fd`, and `set_info_close_on_free`.
- `translate_fds()` converts staged `FileEntry` items into recipient fd reservations, writes the resulting fd numbers into the allocation, emits tracing, and returns a `TranslatedFds` object whose `commit()` installs the files.
- If the allocation survives past the current phase, `keep_alive()` transfers metadata back into the process allocator and suppresses automatic freeing on drop.
- `Drop for Allocation` is the main cleanup path: it completes pending oneway serialization, iterates embedded objects for ref cleanup, schedules deferred fd closes when needed, optionally zeroes the buffer, and finally calls `process.buffer_raw_free`.

## Dependencies

- Kernel Rust APIs for files, fd reservation, user-copy, typed byte transmutation, reference-counted pointers, and allocation vectors.
- Binder-local modules: `deferred_close::DeferredFdCloser`, `defs`, `node::{Node, NodeRef}`, `process::Process`, and `DArc`.
- Underlying process page-management and buffer-management methods such as `pages.copy_from_user_slice`, `buffer_make_freeable`, `buffer_raw_free`, `insert_or_update_handle`, `update_ref`, and `update_node`.

## Integration Points

- Transaction assembly code can use `Allocation` as the canonical place to store per-buffer bookkeeping that must survive until delivery or cleanup.
- Node/reference accounting integrates through `AllocationView::transfer_binder_object()` and `cleanup_object()`, which translate between local binder objects and remote handles while preserving refcounts.
- File-descriptor passing integrates through staged `FileEntry` values, `translate_fds()`, and deferred close-on-free handling.
- The drop path depends on `DeferredFdCloser` to safely close recipient fds only when the current task returns to userspace.

## Risks

- Cleanup behavior is intentionally implicit in `Drop`, so accidental moves, early drops, or missing `keep_alive()` calls can change transaction semantics from successful delivery to failure cleanup.
- `BinderObject` uses a union plus `MaybeUninit`; correctness depends on maintaining the invariant that all bytes are initialized and `hdr.type_` is validated before typed access.
- `cleanup_object()` currently handles Binder and handle object refcounting but treats other object kinds as no-ops, so future object variants must be added deliberately.
- `translate_fds()` writes fd numbers into the buffer before final installation; callers must either commit or ensure unwind logic drops reservations safely.

## Test/Build Signals

- Build signal: this file exercises kernel Rust features such as `FromBytes`, `AsBytes`, `ARef<File>`, and `FileDescriptorReservation`, so type-level breakage is likely to surface at compile time.
- Runtime signal: correct Binder object refcount behavior should show up as balanced node/ref updates when allocations are dropped or kept alive.
- Runtime signal: fd passing should produce installed recipient fds after `commit()` and deferred close behavior when close-on-free metadata is present.
- Failure signal: warnings like failed clear-on-free or object-cleanup errors in the drop path are strong indicators of malformed offsets/object tables upstream.
