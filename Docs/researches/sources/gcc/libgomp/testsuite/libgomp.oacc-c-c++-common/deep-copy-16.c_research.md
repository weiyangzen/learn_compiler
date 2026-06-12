# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/deep-copy-16.c

## Purpose
This test family validates OpenACC deep-copy and pointer-attachment semantics for structs, nested pointers, linked lists, mapped host objects, and attach/detach reference management.

## Important APIs/Data Structures
Local functions: `zero_arrays`, `alloc_s2`, `main`. Key OpenACC directives here are `#pragma acc enter data copyin(p.m.s2[ :1])`, `#pragma acc parallel loop copy(p.m.s2->e[ :N])`, `#pragma acc exit data delete(p.m.s2[ :1])`, `#pragma acc enter data copyin(p.m.s2->f[ :1])`, `#pragma acc parallel loop copy(p.m.s2->f->a[ :N]) copy(p.m.s2->f->c[ :N])`, `#pragma acc exit data delete(p.m.s2->f[ :1])`, and 22 more. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
Helper routines allocate and zero nested structures, then `main` runs a sequence of increasingly complex `enter data`, `copyin`, `copyout`, and `delete` combinations over nested `str1`/`str2`/`str3`/`str4` graphs. Each phase updates one or more leaf arrays and validates that only the intended branches changed.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering. These tests integrate the mapping table with attach/detach bookkeeping so pointer fields resolve to device allocations rather than stale host addresses.

## Risks
This is the broadest attachment stress test in the batch. Risks include mismatched attach depth, losing track of sibling branches, and copyout/delete operations applied in the wrong order for nested members.

## Test/Build Signals
These are all run tests; success means every pointee observed on the host after the device phase matches the expected iteration count or traversal sum, and any `acc_is_present` checks match the intended cleanup state. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
