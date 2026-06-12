# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/allocate-1.c

## Purpose
Stress-tests the OpenMP `allocate` clause across a wide range of directives: `parallel`, `teams`, `for`, `task`, `scope`, reductions, `lastprivate`, and `linear`. The test checks that clause-controlled allocation uses the requested allocator and produces the expected alignment side effects.

## Important APIs / Data Structures
The file defines helper routines `foo` and `bar`, structure `struct S`, and uses `omp_allocator_handle_t` plus runtime APIs such as `omp_init_allocator`, `omp_set_default_allocator`, and `omp_destroy_allocator`. The OpenMP constructs themselves are the main interface surface: `allocate(...)`, `allocate (h: ...)`, reduction clauses, `task`, `scope`, `masked`, and `teams`.

## Control Flow
`main` creates a 64-byte aligned allocator, then calls `foo` under multiple default-allocator settings and expected-alignment flags. Inside `foo`, a long sequence of OpenMP regions mutates private, firstprivate, reduction, and task-local objects while checking both semantic results and whether relevant addresses satisfy 64-byte alignment when the custom allocator should be in effect.

## Dependencies
The file depends on `<omp.h>`, `<stdlib.h>`, and `<stdint.h>`, plus a runtime/compiler with broad OpenMP 5 `allocate` clause support. It does not use project-local helper headers.

## Integration Points
This test is the directive-level counterpart to the allocator API tests: instead of calling `omp_alloc` directly, it checks compiler lowering into runtime-managed storage selection. It relies on `teams.c` and `team.c` for nested `teams`/`parallel` behavior and on allocator runtime support for the requested handle.

## Risks
The case matrix is large, so regressions can hide in one directive form while others pass. Address-based alignment checks are also implementation-sensitive for partial privatization, which is why the test comments note that some objects such as slices of `p` cannot be checked as strictly.

## Test / Build Signals
The file is a run test with many `#pragma omp` forms and explicit aborts. Its breadth makes it a strong integration signal for `allocate` clause lowering and runtime allocator selection.
