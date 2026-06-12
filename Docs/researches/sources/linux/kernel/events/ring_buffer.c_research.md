# Research: sources/linux/kernel/events/ring_buffer.c

## Purpose
This file implements perf event ring-buffer storage, output reservation/commit, wakeups, mmap page translation, and AUX buffer allocation and commit logic. It supports both regular page-backed buffers and `CONFIG_PERF_USE_VMALLOC` buffers.

## Important APIs and Data Structures
The implementation operates on `struct perf_buffer` from `internal.h` and `struct perf_output_handle`. Main APIs include `perf_output_begin_forward()`, `perf_output_begin_backward()`, `perf_output_begin()`, `perf_output_copy()`, `perf_output_skip()`, `perf_output_end()`, `perf_aux_output_begin()`, `perf_aux_output_end()`, `perf_aux_output_skip()`, `perf_get_aux()`, `perf_output_copy_aux()`, `rb_alloc_aux()`, `rb_free_aux()`, `rb_alloc()`, `rb_free()`, and `perf_mmap_to_page()`.

## Control Flow
Normal event output begins by resolving inherited events to the parent, taking an RCU read-side reference, checking pause/lost state, reserving space with `local_try_cmpxchg()` on `rb->head`, and initializing the handle to the correct page and offset. Writers publish `data_head` only when the outermost nested writer exits, with barriers pairing against mmap readers. AUX output takes a buffer reference, validates AUX mmap/refcount state, reserves an AUX transaction, lets hardware write, and then commits by updating `aux_head`, optionally emitting a `PERF_RECORD_AUX`, waking readers, dropping AUX references, and releasing the ring buffer.

## Dependencies
The file depends on perf event core state, IRQ work wakeups, poll/fasync notification, circular buffer macros, mmap page APIs, vmalloc or page allocation, PMU AUX callbacks (`setup_aux()` and `free_aux()`), memory barriers, refcounts, and nospec array indexing for AUX page lookups.

## Integration Points
Perf PMUs call the output APIs to write records and AUX tracing data. User space integrates through the mmap metadata page fields `data_head`, `data_tail`, `aux_head`, and `aux_tail`. `perf_mmap_to_page()` maps either the metadata/data pages or the AUX page range depending on `pgoff`.

## Risks
The code is barrier-sensitive because producers can run from IRQ/NMI contexts while user space consumes from another CPU. Lost-record accounting must include the synthetic `PERF_RECORD_LOST` size before reservation. AUX transactions are intentionally non-nestable and depend on PMU drivers to provide hardware-specific ordering before `perf_aux_output_end()`. Allocation paths must clean partially allocated data/AUX pages exactly once. The source snapshot contains a duplicated local declaration in `rb_alloc_aux_page()`, which is a build-risk signal if not removed elsewhere.

## Test and Build Signals
Build coverage should include both `CONFIG_PERF_USE_VMALLOC` and non-vmalloc paths. Runtime signals include perf mmap readers seeing monotonic heads, wakeups firing when watermarks are crossed, lost events being reported instead of silently dropped, AUX buffers refusing unsupported PMUs with `-EOPNOTSUPP`, and `perf_mmap_to_page()` returning valid data or AUX pages within bounds.
