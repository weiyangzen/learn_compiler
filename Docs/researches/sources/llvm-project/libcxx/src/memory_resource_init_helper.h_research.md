# Research: sources/llvm-project/libcxx/src/memory_resource_init_helper.h

## Purpose
This small implementation-only header defines the static `ResourceInitHelper res_init` object used by `memory_resource.cpp` to construct PMR singleton resources with maximum initialization priority while suppressing user-facing diagnostics for the reserved priority attribute.

## Important APIs/data structures
The only data structure is `static constinit ResourceInitHelper res_init _LIBCPP_INIT_PRIORITY_MAX;`. `ResourceInitHelper` is declared in the including translation unit, so this header is intentionally not self-contained.

## Control flow
When included from inside the anonymous namespace in `memory_resource.cpp`, the declaration defines the static storage object before the resource accessor functions use it. `#pragma GCC system_header` makes the compiler treat this include as a system header, avoiding warnings about implementation-reserved initialization priority.

## Dependencies
The header depends on the including file to define `ResourceInitHelper`, `_LIBCPP_INIT_PRIORITY_MAX`, and a context where `static constinit` is valid. It has no independent includes or namespace management.

## Integration points
`pmr::new_delete_resource()`, `pmr::null_memory_resource()`, and the default PMR resource storage all take addresses inside `res_init.resources`. The header is therefore part of PMR singleton initialization and process startup behavior.

## Risks
This file is fragile because it relies on textual inclusion in exactly the right scope. Moving it, including it twice, or including it without the expected `ResourceInitHelper` definition would break compilation or create multiple singleton objects. Initialization-priority changes can regress static initialization order for PMR resources.

## Test/build signals
Signals include successful builds of `memory_resource.cpp` under compilers that warn about `init_priority`, static initialization tests for PMR resource access before `main`, and ABI/runtime tests that `new_delete_resource()` and `null_memory_resource()` return stable singleton addresses.
