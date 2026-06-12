# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_new_delete.cpp

## Purpose
This file provides weak interceptors for C++ `operator new` and `operator delete` families, routing them through the HWASan allocator when configured. On Android, it preserves ABI compatibility by forwarding legacy operator replacements to malloc/free when replacement is otherwise disabled.

## Important APIs/Data Structures
The file defines macro bodies for throwing, nothrow, array, aligned, sized, and sized-aligned new/delete forms. It fakes `std::nothrow_t` and `std::align_val_t` to avoid including `<new>`.

## Control Flow
New operators collect malloc stack traces, allocate through `hwasan_malloc` or `hwasan_memalign`, and report OOM for throwing forms. Delete operators collect stack traces and call `hwasan_free` when the pointer is non-null. Android fallback bodies call plain `malloc` and `free`.

## Dependencies
It depends on `hwasan.h`, interception attributes, sanitizer allocator headers, allocation reporting, and standard size/stdlib headers. Inclusion of aligned overloads depends on `OPERATOR_NEW_BODY_ALIGN` being defined.

## Integration Points
The file is built as `RTHwasan_cxx` and linked into the C++ HWASan runtime. It integrates C++ allocation syntax with the same tagging, metadata, and reporting behavior as C allocation wrappers.

## Risks
Weak operator definitions interact with user-provided replacements and platform C++ ABI rules. The TODO notes throwing forms report OOM rather than throwing `std::bad_alloc`. Android ABI preservation means behavior differs by platform/configuration.

## Test/Build Signals
C++ allocation/deallocation tests, aligned allocation tests, and Android ABI compatibility builds validate this file. Link behavior with user-defined operators is an important integration signal.
