# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_libcdep.cpp

## Purpose
This source file collects sanitizer-common helpers that depend on full libc and process services. It includes background memory-limit monitoring, syslog output, shadow-memory reservation helpers, sandbox coordination, and a memcpy fallback that tolerates partially unreadable source ranges.

## Important APIs/Data Structures
Key entry points include `BackgroundThread`, `MaybeStartBackgroudThread`, `WriteToSyslog`, `SetSandboxingCallback`, `ReservedAddressRange::InitAligned`, `ReserveShadowMemoryRange`, `ProtectGap`, `MemCpyAccessible`, and the weak interface hook `__sanitizer_sandbox_on_notify`. The file also provides weak defaults for `StackDepotGetStats` and `StackDepotStopBackgroundThread`.

## Control Flow
When RSS limits or heap profiling are enabled, `MaybeStartBackgroudThread` spawns `BackgroundThread`, which wakes every 100 ms, prints growth diagnostics, enforces hard and soft RSS limits, and optionally dumps heap profiles. Shadow helpers reserve or protect address-space regions and abort on failure. `MemCpyAccessible` first tries a direct copy, then falls back to page-granularity `TryMemCpy`/zero-fill slices. Sandbox notify stops background depot work, runs platform preparation, and then invokes a user callback if present.

## Dependencies
The file depends on allocator interfaces, common flags, internal thread creation, process maps, stack depot stats, mmap helpers, and platform-specific sandbox preparation routines.

## Integration Points
This file is shared by sanitizers such as ASan and TSan. Runtime initialization can start the background monitor, shadow-memory setup calls into the mapping helpers, and sandboxing support routes through `__sanitizer_sandbox_on_notify`.

## Risks
There are several intentionally aggressive failure modes: shadow-map reservation and gap protection abort on failure, the background thread can terminate the process when hard RSS is exceeded, and the heap profile path depends on weak stack-depot support being present. `MemCpyAccessible` also trades fidelity for survivability by zeroing unreadable pages.

## Test/Build Signals
Large sections are platform-gated, notably the background thread on Linux/NetBSD and shadow reservation outside Fuchsia. The weak defaults are a build signal that the file is meant to link cleanly even when optional stack-depot pieces are absent.
