# Research: sources/gcc/libsanitizer/tsan/tsan_platform_linux.cpp

## Purpose
This file provides Linux, FreeBSD, and NetBSD implementations of TSan's platform hooks. It validates the process memory layout, handles re-exec when the environment is incompatible, gathers memory-profile data, and exposes several low-level helpers for file-descriptor extraction, TLS modeling, and `longjmp` stack recovery.

## Important APIs/data structures
- `vmaSize` is the runtime-detected virtual address width used by `tsan_platform.h`.
- `WriteMemoryProfile` classifies RSS into `MemShadow`, `MemMeta`, `MemFile`, `MemMmap`, `MemHeap`, and `MemOther`.
- `MapRodata` and `InitializeShadowMemoryPlatform` mark read-only executable mappings with `Shadow::kRodata` so accesses there skip race work.
- `ReExecIfNeeded` is the major environment repair function. It checks unlimited stack, limited address space, ASLR-related incompatibility, and calls `ReExec()` after modifying limits or personality flags.
- `InitializePlatformEarly` derives `vmaSize` from the current frame address, validates it against supported widths for each architecture, and triggers early re-exec checks.
- `InitializePlatform` finalizes longjmp-key setup, repeats compatibility checks after allocator setup, and forces a fatal map dump on unexpected incompatibility.
- Helper APIs include `ExtractResolvFDs`, `ExtractRecvmsgFDs`, `ExtractLongJmpSp`, `ImitateTlsWrite`, and `call_pthread_cancel_with_cleanup`.

## Control flow
Startup flows through `InitializePlatformEarly`, which computes `vmaSize`, rejects unsupported VMA widths, and calls `ReExecIfNeeded(false)` before heap setup. `InitializePlatform` then optionally initializes the glibc/bionic longjmp XOR key, reruns layout validation with `ReExecIfNeeded(true)`, and finally requires `CheckAndProtect(true, true, true)` to succeed. At runtime, helper functions are called from interceptors and report reconstruction: TLS writes are imitated after thread startup, received or resolver-owned file descriptors are surfaced to TSan bookkeeping, and `ExtractLongJmpSp` reverses libc-specific mangling when the runtime unwinds through setjmp buffers.

## Dependencies
The file depends on sanitizer common OS layers such as `sanitizer_linux.h`, `sanitizer_posix.h`, `sanitizer_procmaps.h`, `sanitizer_stackdepot.h`, and `sanitizer_stoptheworld.h`, plus TSan runtime state from `tsan_flags.h`, `tsan_platform.h`, and `tsan_rtl.h`. It also depends directly on libc and kernel APIs like `personality`, `pthread`, `recvmsg` ancillary data, resolver internals, and `jmp_buf` layout details.

## Integration points
`tsan_rtl.cpp` calls `InitializePlatformEarly` and `InitializePlatform` during `Initialize`. `tsan_platform_posix.cpp` supplies `CheckAndProtect`, which this file relies on for layout validation. The assembly setjmp interceptors funnel through `ExtractLongJmpSp` support, and thread/TLS setup in `tsan_rtl.cpp` uses `ImitateTlsWrite`. Memory profiler output produced here is emitted by the background thread in `tsan_rtl.cpp`.

## Risks
This file is intentionally close to unstable ABI details. It relies on architecture- and libc-specific `jmp_buf` slots, thread-pointer mangling, Android ASLR behavior, glibc resolver internals, and ancillary socket control-message layout. Any libc or kernel change can convert these helpers from “best effort” to fatal initialization failure or subtle wrong-stack restoration. Re-exec logic is also high leverage: if the heuristic is wrong, the process can loop or abort early.

## Test/build signals
The code is heavily gated by `SANITIZER_LINUX`, `SANITIZER_FREEBSD`, `SANITIZER_NETBSD`, `SANITIZER_ANDROID`, architecture macros, and `SANITIZER_GO`. It emits concrete fatal and warning messages for unsupported VMA widths and incompatible layouts, which are strong runtime validation signals. Presence of `INIT_LONGJMP_XOR_KEY` logic and explicit slot constants for multiple architectures is also a build-time signal that these paths are expected to compile only on tightly scoped targets.
