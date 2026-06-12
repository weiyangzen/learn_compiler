# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_new_delete.cpp

## Purpose
Defines C++ `operator new` and `operator delete` replacements for MemProf. It routes scalar, array, nothrow, aligned, sized, and aligned-sized forms into the MemProf allocator.

## Important APIs/Data Structures
Important macros and APIs include `OPERATOR_NEW_BODY`, `OPERATOR_NEW_BODY_ALIGN`, delete body macros, `CXX_OPERATOR_ATTRIBUTE`, and definitions for standard new/delete overloads using `FROM_NEW` or `FROM_NEW_BR`.

## Control Flow
The flow for new ensures MemProf initialization, captures a malloc stack, allocates through `memprof_memalign` or `memprof_malloc`, and reports OOM for throwing forms. Delete captures a free stack where needed and delegates to `memprof_delete` or `memprof_free` with allocation type metadata.

## Dependencies
Depends on MemProf allocator, stack, interceptor attributes, sanitizer allocator reports, and C++ ABI declarations for `std::nothrow_t` and `std::align_val_t`.

## Integration Points
Integrates with compiler-generated C++ allocation calls and complements C malloc replacement in `memprof_malloc_linux.cpp`. Allocation type tagging helps distinguish new, new[], and malloc-origin memory.

## Risks
Risks include incomplete overload coverage for evolving C++ standards, alignment conversion errors, behavior differences for throwing OOM, and mismatched allocation/deallocation type expectations.

## Test/Build Signals
Build signals are inclusion in `MEMPROF_CXX_SOURCES` and static/dynamic runtime C++ objects. Tests should cover scalar/array, nothrow, aligned, sized, and aligned-sized delete forms.

