# Research: sources/llvm-project/compiler-rt/lib/asan/asan_malloc_win.cpp

## Purpose
This Windows-only file implements ASan replacements and interceptors for CRT allocation APIs, Win32 heap APIs, and optional RTL heap hooks.

## Important APIs/Data Structures
It defines CRT replacements for `_msize`, `free`, `malloc`, `calloc`, `realloc`, `_recalloc`, `_expand`, debug aliases, exported `__asan_*` allocation wrappers, WinAPI interceptors for `HeapAlloc`, `HeapFree`, `HeapReAlloc`, `HeapSize`, RTL interceptors, `SharedReAlloc`, and `ReplaceSystemMalloc`.

## Control Flow
CRT functions capture stack traces and call ASan allocator routines. Heap interceptors either fall back to real heap APIs for unsupported flags, uninitialized runtime, or RTL-owned blocks, or route allocations through ASan. `SharedReAlloc` handles ownership transitions between RTL and ASan allocators, zero-size behavior, `HEAP_ZERO_MEMORY`, and unsupported in-place realloc.

## Dependencies
It depends on ASan allocator/interceptors/internal/stack, sanitizer allocator interface, and interception support. It intentionally avoids including `windows.h`.

## Integration Points
Windows ASan startup calls `ReplaceSystemMalloc` to override CRT symbols and optionally hook lower-level heap and RTL functions. Static thunk code imports the exported `__asan_*` wrappers.

## Risks
Ownership detection across CRT, Win32 heap, RTL heap, and ASan allocator is complex. Unsupported heap flags can force fallback or checks. In-place realloc is only partially supported.

## Test/Build Signals
Windows allocator tests should cover CRT debug aliases, Win32 heap APIs, RTL hooks with `windows_hook_rtl_allocators`, zero-size realloc, ownership transfer, and unsupported flag behavior.
