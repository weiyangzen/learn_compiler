# Research: sources/gcc/libsanitizer/hwasan/hwasan_linux.cpp

## Purpose
This file implements Linux/NetBSD/FreeBSD-specific HWASan runtime support: shadow layout selection, tagged-address ABI negotiation, thread/TLS setup, signal decoding for tag mismatches, shadow writes, atfork/exit handling, and thread entry/exit hooks.

## Important APIs/Data Structures
Important globals are `kLowMemStart`, `kLowMemEnd`, `kHighMemStart`, `kHighMemEnd`, and the shadow range globals shared from `hwasan.cpp`. Important functions include `InitializeOsSupport`, `InitShadow`, `InitThreads`, `MemIsApp`, `HwasanTSDInit`, `HwasanTSDThreadInit`, `AndroidTestTlsSlot`, `HwasanOnDeadlySignal`, `TagMemoryAligned`, `HwasanInstallAtForkHandler`, `InstallAtExitCheckLeaks`, `__hwasan_thread_enter`, and `__hwasan_thread_exit`. `AccessInfo` reconstruction in `GetAccessInfo` is central to trap decoding.

## Control Flow
Startup negotiates the kernel tagged-address ABI with `prctl`/`arch_prctl`, then computes shadow placement, reserves shadow ranges, and carves out thread-list storage just below the shadow base. TLS and TSD setup differ for Android versus other targets. At runtime, signal handling tries to interpret `SIGTRAP` as a HWASan access violation by decoding architecture-specific trap encodings and then calling `HandleTagMismatch`; otherwise it falls back to generic deadly-signal handling. Shadow tagging uses `memset` or `MADV_DONTNEED`-style zeroing depending on range size. At fork, it coordinates locks with LSan and StackDepot, and thread entry/exit hooks synchronize thread-list lifetime.

## Dependencies
It depends on `hwasan_dynamic_shadow.h`, `hwasan_report.h`, thread/thread-list code, `sanitizer_common` mapping/signal/procmap helpers, `sanitizer_stackdepot`, libc/pthread/signal system headers, and optional LSan hooks.

## Integration Points
This file is the platform implementation backing declarations in `hwasan.h` and is invoked directly from `hwasan.cpp`. It must stay synchronized with trap emission in `hwasan_checks.h`, with interceptor-managed thread lifecycle in `hwasan_interceptors.cpp`, and with allocator tagging routines that call `TagMemoryAligned`.

## Risks
The highest-risk areas are trap decoding, kernel ABI negotiation, and shadow memory layout. Architecture-specific assumptions are encoded in both emitted trap bytes and register locations. A platform mismatch here can prevent startup entirely or make memory violations impossible to decode correctly.

## Test/Build Signals
Signals include fatal messages when tagged-address ABI enablement fails, verbose address-space layout printing, Android TLS slot self-test logic, and pthread/TSD setup branches. Platform sanitizer tests for trap handling, thread creation, and shadow mapping are the strongest runtime signals.
