# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_fuchsia.cpp

## Purpose
This file is the Fuchsia-specific implementation of common sanitizer OS/runtime hooks. It replaces the generic POSIX filesystem/reporting path with Zircon syscalls, custom memory mapping logic, and startup wiring suitable for Fuchsia processes.

## Important APIs/Data Structures
- Process/time/thread primitives: `internal__exit`, `internal_sched_yield`, `internal_usleep`, `NanoTime`, `MonotonicNanoTime`, `internal_getpid`, `GetTid`
- Memory primitives: `InitShadowBounds`, `GetMaxUserVirtualAddress`, `MmapOrDie`, `ReservedAddressRange::{Init,Map,MapOrDie,Unmap}`, `UnmapOrDie`, `ReleaseMemoryPagesToOS`
- Logging/startup hooks: `RawWrite`, `CatastrophicErrorWrite`, `__sanitizer_startup_hook`
- Environment/binary helpers: `GetEnv`, `ReadBinaryName`, `GetRandom`, `GetNumberOfCPUs`
- Fuchsia-specific state: `ShadowBounds`, `StoredArgv`, `StoredEnviron`, `MainThreadStackBase`, `MainThreadStackSize`, and the heap VMAR handle

## Control Flow
- Startup stores `argv`, `envp`, and main-thread stack bounds, then calls `EarlySanitizerInit`
- Anonymous mappings create a VMO, try to map it into a dedicated sanitizer heap VMAR, and fall back to the root VMAR if needed
- Reserved ranges allocate a VMAR up front and later map/unmap subranges inside it
- `RawWrite` buffers thread-local text until newline boundaries and flushes complete lines via `__sanitizer_log_write`
- Some generic hooks are stubs or deliberately unimplemented on Fuchsia, such as `internal_dlinfo`, `GetRSS`, and file reading

## Dependencies
- `sanitizer_fuchsia.h`, `sanitizer_common.h`, `sanitizer_interface_internal.h`, `sanitizer_libc.h`, `sanitizer_mutex.h`
- Zircon and pthread headers for syscalls, clocks, VMAR/VMO management, futexes, and stack discovery

## Integration Points
Every sanitizer built for Fuchsia depends on this file for process identity, virtual-address-space sizing, shadow bounds, internal heap mappings, and user-visible logging behavior. The exported `__sanitizer_startup_hook` is a key runtime entry point.

## Risks
- Several features are stubs or `UNIMPLEMENTED`, so portability is incomplete relative to POSIX targets.
- Mapping logic is more complex than the generic path and relies on VMAR fallback semantics.
- `ReadFileToBuffer` is unsupported, so config patterns that assume file access cannot work unchanged on Fuchsia.

## Test/Build Signals
- Entire file is gated by `#if SANITIZER_FUCHSIA`.
- Runtime checks aggressively validate Zircon syscall results with `CHECK_EQ`.
- TODO/FIXME comments mark known gaps in process map dumping, memcpy probing, RSS reporting, and thread helpers.
