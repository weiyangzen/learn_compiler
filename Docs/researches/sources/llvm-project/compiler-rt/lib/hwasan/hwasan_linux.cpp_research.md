# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_linux.cpp

## Purpose
This file implements Linux, NetBSD, and FreeBSD platform support for HWASan. It sets up tagged address ABI support, maps shadow memory, manages thread TLS/TSD, decodes trap-based tag mismatch signals, tags memory efficiently, and installs fork/leak handlers.

## Important APIs/Data Structures
Important globals are TLS `__hwasan_tls`, memory range globals `kLowMemStart`, `kLowMemEnd`, `kHighMemStart`, and `kHighMemEnd`. Key functions include `InitializeOsSupport`, `InitShadow`, `InitThreads`, `MemIsApp`, `HwasanTSDInit`, `GetCurrentThreadLongPtr`, `GetAccessInfo`, `HwasanOnDeadlySignal`, `Thread::InitStackAndTls`, `TagMemoryAligned`, `HwasanInstallAtForkHandler`, `InstallAtExitCheckLeaks`, `__hwasan_thread_enter`, and `__hwasan_thread_exit`.

## Control Flow
Initialization checks or enables the platform tagged-address ABI, computes shadow and application memory ranges, reserves low/high shadow, protects gaps, reserves thread-list space below shadow, and creates the main thread. On SIGTRAP, `GetAccessInfo` decodes architecture-specific trap payloads and dispatches to `HandleTagMismatch`. Thread enter/exit creates or releases HWASan thread objects.

## Dependencies
The file depends on POSIX/ELF/pthread/signal headers, dynamic shadow, mapping, report, thread/thread-list internals, sanitizer common, process maps, and stack depot. It uses platform syscalls such as `prctl` and `arch_prctl`.

## Integration Points
`hwasan.cpp` calls platform functions during startup and signal handling. `hwasan_checks.h` emits trap encodings decoded here. Allocator and poisoning code rely on `TagMemoryAligned`. LSan uses fork and leak-check hooks.

## Risks
Address-space layout and kernel tagged-address ABI behavior are platform-critical. Trap decoding must match code generation for AArch64, x86_64, and RISC-V. Thread exit blocks signals on glibc to avoid handlers observing stale TLS.

## Test/Build Signals
Signals include successful HWASan startup on supported Unix platforms, correct shadow map output under verbosity, tag-mismatch reports from SIGTRAP, pthread lifecycle tests, fork/leak tests, and memory tagging behavior on large clears.
