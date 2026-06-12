# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/vector.c

## Purpose

`vector.c` implements a small heap-backed generic vector container for AMD Display Core code. It stores elements of a caller-specified byte size, tracks count and capacity, supports insertion/removal/access, and provides construction/destruction helpers for stack-owned and heap-owned vector objects.

## Important APIs and Data Structures

- `struct vector` is declared in `include/vector.h` and contains at least `container`, `capacity`, `struct_size`, `count`, and `ctx` fields as used here.
- `dal_vector_construct()` initializes caller-provided storage with a nonzero capacity and element size.
- `dal_vector_create()` allocates and constructs a heap-owned vector object.
- `dal_vector_presized_create()` allocates a heap-owned vector with `count == capacity` and optionally fills each element from an initial value.
- `dal_vector_destruct()` frees the backing container and resets count/capacity.
- `dal_vector_destroy()` destructs a heap-owned vector, frees the object, and nulls the caller's pointer.
- `dal_vector_get_count()`, `dal_vector_capacity()`, and `dal_vector_at_index()` expose basic state and indexed element access.
- `dal_vector_set_at_index()`, `dal_vector_insert_at()`, `dal_vector_append()`, `dal_vector_remove_at_index()`, and `dal_vector_clear()` mutate contents.
- `dal_vector_clone()` creates a new vector with copied backing storage.
- `dal_vector_reserve()` grows capacity using `krealloc()`.

## Control Flow

Construction validates nonzero element size and capacity/count, allocates zeroed storage with `kcalloc()`, and records metadata. The presized constructor optionally repeats an initial element into every slot, otherwise it relies on zero initialization.

Access checks return `NULL` for out-of-range indices or missing containers. Set operations call `dal_vector_at_index()` and trigger `BREAK_TO_DEBUGGER()` if the target is invalid. Removal shifts following bytes left with `memmove()` unless the removed element is already the last one.

Insertion grows capacity by doubling when full, computes the insertion address, shifts existing elements right when inserting before the current end, copies the new element, and increments count. Append delegates to insertion at `count`.

Clone creates either a normal empty clone preserving original capacity or a presized clone with `count` elements, then copies `capacity * struct_size` bytes from the source container. Reserve ignores requests that do not increase capacity and otherwise replaces the backing allocation on successful `krealloc()`.

## Dependencies

The file includes `dm_services.h` and `include/vector.h`. It depends on kernel memory allocation helpers (`kcalloc`, `krealloc`, `kfree`, `GFP_KERNEL`), `memmove()`, AMD debug macro `BREAK_TO_DEBUGGER()`, and `struct dc_context` storage for the vector's owning display context.

## Integration Points

This vector provides a generic container for Display Core modules that need growable arrays without type-specific list implementations. Callers are responsible for providing the element size and treating returned `void *` pointers as the expected element type. The stored `dc_context` is propagated into clones and heap-created vectors, which keeps the container tied to Display Core ownership context even though this implementation does not otherwise use `ctx`.

## Risks

- `dal_vector_insert_at()` does not validate `position <= count`; a caller passing a larger position can compute an out-of-bounds insertion address.
- Capacity growth doubles the old capacity without overflow checks on `old_capacity * 2` or `capacity * struct_size`.
- Pointer arithmetic is performed on `void *`, which relies on compiler extensions rather than standard C pointer arithmetic.
- `dal_vector_clone()` copies `vec_cloned->capacity * struct_size` bytes from the source. For non-empty clones, cloned capacity equals source count, so spare capacity is not preserved; for empty clones, original capacity is preserved.
- Elements are byte-copied and not destructed individually, so the container is only safe for trivially movable payloads or payloads whose owners handle nested resources separately.
- The typo in `dal_vector_presized_costruct()` is harmless for linkage because it is static, but it can hinder searches.

## Test and Build Signals

Build signals include successful compilation of Display Core modules including `include/vector.h`. Focused tests should cover construct/create failure paths, append growth, insertion at beginning/middle/end, invalid insertion indices, removal shift behavior, set/access bounds checks, clear preserving capacity, reserve behavior, clone semantics for empty and non-empty vectors, and large capacity values that could overflow allocation sizing.
