# Research: sources/gcc/libiberty/obstack.c

## Purpose
This file provides the out-of-line implementation behind GNU obstack macros. It initializes object stacks, grows them by chaining heap chunks, frees back to a chosen object boundary, reports allocation membership for debugging, and exposes aggregate memory usage. It also defines the default allocation-failure path when the caller does not override it.

## Important APIs/data structures
- `_obstack_begin` and `_obstack_begin_1` initialize a `struct obstack` with either plain or extra-argument allocation callbacks.
- `_obstack_newchunk` allocates a larger chunk, copies the current partially built object, and may free the old chunk if it only held that object.
- `_obstack_free`, `_obstack_allocated_p`, and `_obstack_memory_used` provide reclamation, validation, and accounting.
- Key structures are `struct obstack` and `struct _obstack_chunk`; the implementation relies on `chunk`, `object_base`, `next_free`, `chunk_limit`, `alignment_mask`, `maybe_empty_object`, and the callback unions in the obstack header.

## Control flow
Initialization routes through `_obstack_begin_worker`, which chooses default alignment and chunk sizing, allocates the first chunk through `call_chunkfun`, and aligns `object_base`. Growth routes through `_obstack_newchunk`, which computes a larger size using current object length plus slack, allocates a new chunk, copies the current object, and updates the chunk chain. Freeing walks backward through `prev` links until the target object falls within the current chunk. The error path uses `obstack_alloc_failed_handler`, which defaults to printing `"memory exhausted"` and exiting.

## Dependencies
It depends on `obstack.h` for layout and macros, `config.h` outside glibc, libc allocation/free callbacks supplied by the caller, and portability helpers such as `__alignof__`, `uintptr`-sized types, `memcpy`, `abort`, `fprintf`, and optional gettext/libintl support.

## Integration points
The implementation is tightly coupled to the macro interface in `obstack.h`; the file comment explicitly says `_OBSTACK_INTERFACE_VERSION` must track incompatible header/runtime changes. Callers integrate by embedding `struct obstack`, supplying chunk alloc/free callbacks, and using obstack macros that eventually land in these helper functions.

## Risks
Chunk sizing arithmetic is carefully overflow-guarded but still easy to break if modified. Alignment semantics are subtle and shared with header macros. `_obstack_free` aborts if given a pointer not owned by the obstack. The default failure handler exits the process, so library consumers must override it if they need recovery.

## Test/build signals
There is no self-test in this file. Build behavior is strongly controlled by configuration: it can elide itself entirely when an equivalent glibc obstack ABI is available, and it conditionally compiles localization and `_Noreturn` support. The top-of-file interface-version note is a strong maintenance signal that header/runtime compatibility is part of the build contract.
