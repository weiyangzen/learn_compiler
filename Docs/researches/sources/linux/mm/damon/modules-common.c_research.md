# Research: sources/linux/mm/damon/modules-common.c

## Purpose

`modules-common.c` provides shared setup code for DAMON policy modules that operate on physical addresses. In this subset, it centralizes creation of a paddr DAMON context with one target.

## Important APIs/Data Structures

- `damon_modules_new_paddr_ctx_target()` allocates a `struct damon_ctx`, selects `DAMON_OPS_PADDR`, allocates a `struct damon_target`, adds it to the context, and returns both through output parameters.
- The function uses core DAMON APIs: `damon_new_ctx()`, `damon_select_ops()`, `damon_destroy_ctx()`, `damon_new_target()`, and `damon_add_target()`.

## Control Flow

The helper first creates a context. If paddr operations are not registered or cannot be selected, it destroys the context and returns `-EINVAL`. It then creates a target; on allocation failure it destroys the context and returns `-ENOMEM`. On success, it adds the target to the context and returns both pointers to the caller.

## Dependencies

The file depends on `linux/damon.h`, registered physical-address DAMON operations, and the declaration in `modules-common.h`. It is built for modules that select `modules-common.o` in the DAMON Makefile.

## Integration Points

DAMON modules such as reclaim, LRU sort, and stat use this helper to avoid duplicating paddr context setup. `lru_sort.c` uses it during initialization and while building temporary parameter contexts for live commits.

## Risks

The helper assumes `DAMON_OPS_PADDR` has already been registered. Callers must still set attributes, target regions, schemes, address units, and lifecycle control. On success, ownership of both returned objects transfers to the caller, who must destroy the context to release the target.

## Test/Build Signals

Build signals include module configurations that add `modules-common.o`. Runtime checks include successful helper return after paddr ops registration, clean `-EINVAL` when paddr ops are unavailable, clean `-ENOMEM` on allocation failure injection, and no leaks when callers destroy the returned context.
