# Research: sources/llvm-project/compiler-rt/lib/BlocksRuntime/runtime.c

## Purpose

`runtime.c` implements BlocksRuntime lifetime management, byref variable copying/releasing, object assignment/disposal helper logic, optional GC/retain-release customization, and debugging dumps.

## Important APIs/Data Structures

Public/SPI functions include `_Block_copy()`, `_Block_release()`, `_Block_object_assign()`, `_Block_object_dispose()`, `Block_size()`, `_Block_use_GC()`, `_Block_use_GC5()`, `_Block_use_RR()`, `_Block_copy_collectable()`, `_Block_dump()`, and `_Block_byref_dump()`. Internal helpers include atomic latching refcount increment/decrement, `_Block_copy_internal()`, `_Block_byref_assign_copy()`, `_Block_byref_release()`, and `_Block_destroy()`.

## Control Flow

Copying a block first handles null, global, heap, stack, and GC states. Stack blocks are allocated, copied, assigned a heap/GC class, initialized with a refcount, and run descriptor copy helpers when present. Release decrements heap refcounts and destroys/deallocates only on the final reference. Byref copy moves stack byref cells to heap storage, updates forwarding pointers, and calls byref keep helpers; disposal uses forwarding cells and byref destroy helpers. Object assign/dispose dispatches based on field flags for object, block, byref, and weak cases.

## Dependencies

The file depends on `Block_private.h`, `config.h`, standard C headers, platform availability/target headers when present, and one of OSAtomic, Windows interlocked, or GCC/Clang `__sync_bool_compare_and_swap` primitives.

## Integration Points

Clang-generated block helper functions call this runtime. Objective-C or GC environments can inject allocator, assignment, weak assignment, memmove, retain, and release behavior through `_Block_use_GC*()` and `_Block_use_RR()`.

## Risks

The implementation is sensitive to ABI flags, forwarding pointers, and atomic refcount latching. Incorrect flag combinations can leak or over-release captured objects. GC support swaps core memory-management callbacks, and the comments note historical broken GC memmove behavior. `_Block_dump()` is thread-unsafe diagnostic output.

## Test/Build Signals

Build signals include availability of a supported compare-and-swap primitive. Runtime tests should cover stack-to-heap block copies, global block no-op copies, heap refcounting, byref forwarding, nested block/object captures, weak byref handling, collectable copies, and custom RR/GC callback invocation.
