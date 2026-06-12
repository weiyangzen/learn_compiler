# Research: sources/llvm-project/compiler-rt/lib/asan/asan_linux.cpp

## Purpose
This file implements Linux and Unix-like ASan platform support for shadow mapping, runtime compatibility checks, ASLR retry, context stack signing, and dynamic symbol lookup.

## Important APIs/Data Structures
Key functions include `FindDynamicShadowStart`, `FindPremappedShadowStart`, `FlushUnneededASanShadowMemory`, `TryReExecWithoutASLR`, `AsanCheckDynamicRTPrereqs`, `AsanCheckIncompatibleRT`, `SignContextStack`, `ReadContextStack`, and `AsanDlSymNext`. It also defines `__asan_rt_version`.

## Control Flow
Dynamic shadow placement maps a shadow region sized from `kHighMemEnd`, optionally using premapped Android ARM shadow. Runtime checks ensure dynamic ASan is first in the DSO list and prevent mixing static and dynamic runtimes. ASLR retry disables randomization and re-execs only as a last resort.

## Dependencies
It depends on POSIX loader and mapping APIs, ASan interceptors/internal/thread headers, premap shadow support, common flags, hashing, libc, and process maps.

## Integration Points
Core initialization calls these platform hooks. Interceptors use context stack signing for `makecontext`/`swapcontext`. Allocator and shadow code call flush and dynamic lookup helpers.

## Risks
`AsanApplyToGlobals` is unimplemented here, unlike Mach-O support. Runtime ordering checks can be disabled by flag but otherwise are fatal. ASLR personality calls may be blocked by sandboxes.

## Test/Build Signals
Unix platform tests should cover dynamic/static runtime conflict detection, LD_PRELOAD ordering, dynamic shadow layout, swapcontext stack unpoisoning, and ASLR fallback behavior.
