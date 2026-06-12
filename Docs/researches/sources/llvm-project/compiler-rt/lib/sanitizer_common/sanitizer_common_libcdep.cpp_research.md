# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_libcdep.cpp

## Purpose
This source file contains sanitizer common runtime helpers that depend on libc or platform services, shared by tools such as ASan and TSan.

## Important APIs/data structures
Major APIs include `BackgroundThread`, `MaybeStartBackgroudThread`, `WriteToSyslog`, `SetSandboxingCallback`, `ReservedAddressRange::InitAligned`, `ReserveShadowMemoryRange`, `ProtectGap`, `MemCpyAccessible`, and weak `__sanitizer_sandbox_on_notify`. Weak fallbacks are provided for stack depot statistics and stopping the stack depot background thread.

## Control flow
On Linux/NetBSD non-Go builds, a background thread may start when RSS limits or heap profiling flags are set. It sleeps, samples RSS, reports growth, enforces hard and soft RSS limits, toggles RSS-exceeded state, and optionally prints heap profiles. Shadow helpers reserve or protect address ranges and abort with process maps on failure. `MemCpyAccessible` first tries a direct copy, then copies page-sized pieces and zeros inaccessible regions. Sandbox notification stops stack-depot background work, prepares platform sandboxing, and invokes a registered callback.

## Dependencies
The file depends on allocator and allocator-interface headers, common flags, process maps, stack depot, thread creation helpers, mmap/protection helpers, syslog writing, `Atexit`/callback mechanisms, and sanitizer internal string utilities.

## Integration points
It is linked into libc-dependent sanitizer runtimes. Common flags drive the background monitor; platform shadow initialization calls the reservation helpers; sandboxed programs use `__sanitizer_sandbox_on_notify`; reporting paths use `WriteToSyslog`.

## Risks
`MaybeStartBackgroudThread` contains a misspelled name that is ABI/internal-source visible. The background thread runs forever and depends on safe internal thread startup. Shadow mapping failures are fatal by design. `MemCpyAccessible` must avoid faults while still producing deterministic output for inaccessible pages.

## Test/build signals
Signals include Linux/NetBSD builds, tests for RSS limits and heap profiling, shadow mapping/protection tests, sandbox notification tests, and fault-tolerant memory-copy tests. Non-supported platforms should build the empty `MaybeStartBackgroudThread` path.
