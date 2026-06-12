# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.c

## Purpose

`dml21_wrapper.c` implements non-FPU lifecycle management for DML 2.1 contexts. It allocates the context and internal DML instance/programming buffers, initializes pointer relationships, destroys owned buffers, and provides deep-copy helpers for context duplication.

## Important APIs/Data Structures

- `dml21_allocate_memory()` allocates `struct dml2_context`, `struct dml2_instance`, and `struct dml2_display_cfg_programming`, then wires `mode_support`, `mode_programming`, and `display_config` pointers.
- `dml21_create()` allocates memory and calls `dml21_init()`.
- `dml21_destroy()` frees the allocated DML instance and programming buffer.
- `dml21_copy()` copies the context, deep-copies internal DML instance and programming storage, restores internal pointers, and reinitializes the DML instance.
- `dml21_create_copy()` allocates a destination context and invokes `dml21_copy()`.

## Control Flow

Creation calls the private allocation helper, which performs three allocation steps and initializes internal pointer aliases after each successful allocation. If allocation succeeds, `dml21_create()` delegates FPU-requiring initialization to `dml21_init()`.

Copying preserves the destination's internal allocation pointers, performs a full `memcpy()` of the context, copies the source internals into the preserved destination buffers, restores all internal pointers to destination-owned storage, and calls `dml2_initialize_instance()` so the copied instance's internal references are refreshed.

Destroy frees only `dml_init.dml2_instance` and `mode_programming.programming`.

## Dependencies

The file includes DML2 internal types, top-level DML API, DCN4 calcs, resource management, wrapper headers, and `dc_fpu.h`. It depends on `vzalloc`, `vfree`, `memcpy`, `dml21_init()`, and `dml2_initialize_instance()`. `DC_RUN_WITH_PREEMPTION_ENABLED` wraps allocations and frees when that macro is available.

## Integration Points

This file is used by DC code that owns the lifetime of `dml2_context`. It is paired with `dml21_wrapper_fpu.c`, which performs initialization and validation requiring FPU protection. The copy helpers support DC state duplication where DML contexts must be independent but carry the same calculated/programming state.

## Risks

`dml21_allocate_memory()` does not free earlier allocations on a later allocation failure. A failed allocation after context or instance allocation can leak memory unless the caller handles cleanup outside this file.

`dml21_destroy()` does not free the `struct dml2_context` itself and does not null-check the input; callers must know ownership and call the matching outer free if one exists.

Raw `memcpy()` of `struct dml2_context` is safe only because the function restores known internal pointers afterward. New pointer fields added to the context may require updates to this copy routine.

## Test/Build Signals

Build signals include successful link against FPU initialization and DML top-level initialization. Runtime signals should include create/destroy leak checks, allocation-failure handling tests, copied contexts with independent DML instance/programming storage, and validation that copied contexts can still run DML APIs after `dml2_initialize_instance()`.
