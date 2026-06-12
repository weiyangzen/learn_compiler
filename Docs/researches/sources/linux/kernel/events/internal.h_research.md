# Research: sources/linux/kernel/events/internal.h

## Purpose
This header defines internal perf event buffer structures and copy helpers shared by perf event implementation files. Its main role in this subset is to describe `struct perf_buffer` and provide ring-buffer/AUX buffer sizing, mapping, output-copy, and recursion-context helpers.

## Important APIs and Data Structures
The key structure is `struct perf_buffer`, which stores reference counts, mmap state, data pages, producer head/nesting state, wakeup watermarks, lost-event counts, event lists, and AUX buffer metadata. Important helpers include `rb_free_rcu()`, `rb_toggle_paused()`, `rb_has_aux()`, `data_page_nr()`, `perf_data_size()`, `perf_aux_size()`, `__output_copy()`, `__output_skip()`, `__output_copy_user()`, `get_recursion_context()`, and `put_recursion_context()`.

## Control Flow
Buffer allocation code initializes a `perf_buffer`, then output paths reserve space and use the generated copy helpers to advance a `perf_output_handle` across pages. The `__DEFINE_OUTPUT_COPY_BODY` macro loops while data remains and the destination page has space, moves to the next ring page at page boundaries, and returns any uncopied length. Recursion helpers reject nested use in the same interrupt context by incrementing a per-context byte and later decrementing it.

## Dependencies
The header depends on hardirq context classification, user-copy routines, reference counting, perf event public types, and configuration symbols such as `CONFIG_PERF_USE_VMALLOC` and `CONFIG_HAVE_PERF_USER_STACK_DUMP`. It also relies on architecture override hooks for `arch_perf_out_copy_user()` and user stack pointer access.

## Integration Points
`ring_buffer.c` consumes the `perf_buffer` layout and inline helpers for allocation, mmap translation, output copying, and AUX state checks. Other perf files can use the declared APIs `rb_alloc()`, `rb_alloc_aux()`, `rb_free_aux()`, `ring_buffer_get()`, `ring_buffer_put()`, `perf_event_wakeup()`, and `perf_mmap_to_page()`.

## Risks
Because this is an internal header, structure layout changes affect all perf ring-buffer users. The copy macro mutates `handle->addr`, `handle->page`, and `handle->size`, so incorrect initialization by callers can corrupt ring-buffer writes. The recursion helper assumes callers pair get/put operations precisely for the interrupt context that acquired the slot.

## Test and Build Signals
Build signals come from successful compilation in both vmalloc and non-vmalloc perf buffer configurations. Runtime confidence comes indirectly through perf sampling output, mmap consumers observing coherent data, AUX buffer users mapping the expected pages, and no recursion-context underflow or stuck busy state.
