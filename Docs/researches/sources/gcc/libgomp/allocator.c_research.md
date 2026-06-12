# Research: sources/gcc/libgomp/allocator.c

## Purpose
This is libgomp's core OpenMP allocator implementation. It parses allocator traits, maps predefined allocators to memory spaces, tracks per-allocation metadata, and implements `omp_alloc`/`omp_free`/`omp_realloc` style APIs with fallback policies.

## Important APIs/Data Structures
Major APIs are `omp_init_allocator`, `omp_destroy_allocator`, `omp_aligned_alloc`, `omp_alloc`, `omp_free`, `omp_aligned_calloc`, `omp_calloc`, `omp_realloc`, `GOMP_alloc`, `GOMP_free`, `GOMP_add_alloc`, and `GOMP_is_alloc`. Important data structures are `struct omp_allocator_data`, `struct omp_mem_header`, the predefined allocator-to-memspace mapping tables, and the Fortran allocation splay tree.

## Control Flow
Allocator creation validates traits, derives alignment/pool/fallback/memspace policy, optionally selects `memkind` or `libnuma` backends, and returns an opaque handle. Allocation paths normalize the requested allocator, reserve pool quota if needed, allocate enough space for a header plus alignment padding, record the original pointer and allocator in the header, and then either return the aligned user pointer or follow fallback rules (`default_mem_fb`, `null_fb`, `abort_fb`, or `allocator_fb`).

## Dependencies
It depends on `libgomp.h`, the generic `MEMSPACE_*` macro contract that target files can override, optional `dlopen`/`dlsym` access to `libnuma` and `libmemkind`, and `splay-tree.h` for Fortran scalar bookkeeping.

## Integration Points
Target-specific wrappers such as `config/linux/allocator.c` and `config/gcn/allocator.c` customize the actual memory-space operations and then include this file. The OpenMP runtime, Fortran front ends, and plugin-managed memory features all converge on this implementation.

## Risks
The file is policy-dense: pool accounting, alignment math, trait validation, fallback recursion, and backend-specific realloc behavior all need to stay consistent. Metadata corruption around `struct omp_mem_header` would break both freeing and quota accounting.

## Test/Build Signals
Useful signals include correct handling of predefined allocators, trait rejection for invalid values, successful pinned/managed/high-bandwidth backends when present, and correct pool-size accounting under concurrent allocation/free workloads.
