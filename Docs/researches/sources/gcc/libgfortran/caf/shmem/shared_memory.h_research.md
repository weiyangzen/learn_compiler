# Research: sources/gcc/libgfortran/caf/shmem/shared_memory.h

## Purpose
`shared_memory.h` defines the offset-based pointer model and lifecycle API for the SHMEM runtime’s mapped memory region.

## Important APIs/data structures
- `global_shared_memory_meta` with `used` and `master`
- `shared_memory_act` holding base pointer, region size, and mapping handle
- `shared_memory` alias as a pointer to `shared_memory_act`
- `shared_mem_ptr` representing offsets rather than raw pointers
- Pointer conversion macros such as `SHMPTR_AS`, `AS_SHMPTR`, `SHMPTR_NULL`, and `SHARED_MEMORY_RAW_ALLOC`

## Control flow
The interface assumes one shared region per runtime instance. Callers initialize it, optionally query/create a single “master” object, allocate aligned subranges, and later clean it up. Offset-based pointers are the key control concept: data structures can be shared across processes without embedding absolute virtual addresses.

## Dependencies
- `thread_support.h`
- Standard size and process-id types

## Integration points
This header underpins `allocator.h`, `hashmap.h`, `sync.h`, and supervisor logic. Nearly every shared data structure in the backend uses `shared_mem_ptr` or the conversion macros.

## Risks
- The `SHMPTR_AS` macro assumes all images mapped the region compatibly.
- Because `shared_mem_ptr` is only an offset, misuse outside the right `shared_memory` context is easy.
- Macro-heavy pointer conversion reduces type safety.

## Test/build signals
- Struct layout and macro correctness are indirectly tested by every SHMEM runtime operation.
- Mapping mismatches or bad offset conversions typically fail catastrophically at runtime.
