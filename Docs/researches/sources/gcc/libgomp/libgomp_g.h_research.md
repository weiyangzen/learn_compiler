# Research: sources/gcc/libgomp/libgomp_g.h

## Purpose
`libgomp_g.h` is the external-ABI prototype header used by the testsuite and compiler-generated code. It declares the `GOMP_*` and `GOACC_*` entry points that the runtime exports.

## Important APIs/Data Structures
- Synchronization ABI: `GOMP_barrier`, `GOMP_critical_*`, `GOMP_atomic_*`.
- Loop/work-share ABI: `GOMP_loop_*`, `GOMP_loop_ull_*`, ordered/doacross starts and next-step functions, plus `GOMP_loop_end*`.
- Parallel/task ABI: `GOMP_parallel*`, `GOMP_task*`, `GOMP_sections*`, `GOMP_single*`, `GOMP_scope_start`.
- Target/OpenACC ABI: `GOMP_target*`, `GOMP_teams*`, `GOMP_interop`, `GOACC_*`.
- Allocator/error ABI: `GOMP_alloc`, `GOMP_free`, `GOMP_warning`, `GOMP_error`.

## Control Flow
- This header contains declarations only, so runtime control flow is implemented in the corresponding source files.
- The organization of declarations mirrors major runtime subsystems: barriers, loops, tasks, sections, target offload, and OpenACC.

## Dependencies
- Depends only on standard fixed-width and size types plus `bool`.
- Must stay synchronized with the actual runtime definitions and the compiler lowering rules that emit calls to these symbols.

## Integration Points
- Used by the testsuite to compile directly against the low-level runtime ABI.
- Serves as the bridge between front-end lowering and the concrete implementations scattered across the `libgomp` sources.
- Complements `libgomp.h`, which is internal; this header is specifically for external ABI visibility.

## Risks
- Prototype drift here is high impact: the compiler, testsuite, and runtime must all agree exactly on signatures.
- Because the header spans many subsystems, a change in one area can silently desynchronize the external ABI if this file is not updated.
- The surface area is large enough that partial coverage can miss a broken declaration for a long time.

## Test/Build Signals
- This file is a strong compile-time signal source for ABI consistency.
- Tests that directly call `GOMP_*` or `GOACC_*` symbols rely on these declarations.
- Its breadth makes it a useful checklist for exported-symbol verification during build or packaging.
