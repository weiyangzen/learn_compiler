# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_platform_linux.cpp

## Purpose
This file implements Linux, FreeBSD, and NetBSD platform support for TSan. It handles virtual-memory-size detection, memory layout re-exec policy, memory profiling, rodata shadow optimization, longjmp stack extraction, file descriptor extraction from libc/socket internals, TLS write imitation, pthread cleanup wrapping, and Android-specific thread-state storage.

## Important APIs/Data Structures
The global `vmaSize` records runtime virtual address width. `WriteMemoryProfile` categorizes RSS into shadow, meta, file, mmap, heap, and other buckets. `InitializePlatformEarly` validates VMA size and can re-exec before heap setup. `InitializePlatform` disables core dumps, initializes longjmp mangling keys when needed, rechecks layout, and protects mappings. Other important functions are `ExtractResolvFDs`, `ExtractRecvmsgFDs`, `ExtractLongJmpSp`, `ImitateTlsWrite`, `call_pthread_cancel_with_cleanup`, and Android `cur_thread`/`set_cur_thread`/`cur_thread_finalize`.

## Control Flow
Startup computes `vmaSize` from the current frame, validates it per architecture, and calls `ReExecIfNeeded(false)`. Later `InitializePlatform` optionally initializes the longjmp XOR key, runs `ReExecIfNeeded(true)`, then requires `CheckAndProtect(true, true, true)` to succeed. `ReExecIfNeeded` limits unlimited stacks, restores unlimited address space, and can disable ASLR when mappings are incompatible. The rodata path creates a temporary marker file filled with `Shadow::kRodata` and maps it over shadow for read-only executable app segments.

## Dependencies
The file depends on sanitizer Linux/POSIX helpers, process maps, stack depot, TSan flags, platform mapping helpers, and runtime context. Architecture-specific inline assembly is used for stack-pointer unmangling.

## Integration Points
POSIX shadow initialization calls `InitializeShadowMemoryPlatform`, which maps rodata markers on non-Go builds. Interceptors call fd extraction helpers for resolver and `recvmsg` handling. Setjmp/longjmp support uses `ExtractLongJmpSp`. Thread startup uses `ImitateTlsWrite` to model TLS initialization writes.

## Risks
The memory layout policy is sensitive to ASLR entropy, stack limits, sandboxed `personality`, and architecture-specific jmp_buf layouts. Resolver fd extraction is explicitly a libc-layout hack. Android thread-state fallback must avoid races around destroyed thread state and TLS flag bits.

## Test/Build Signals
Signals include platform startup under supported VMA sizes, fatal diagnostics for unsupported ranges, successful re-exec with limited stacks or ASLR changes, fd tracking for resolver/socket-passed descriptors, and setjmp/longjmp tests that recover correct stack pointers.
