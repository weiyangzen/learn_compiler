# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/fuchsia.cpp

## Purpose
`fuchsia.cpp` implements Scudo’s legacy platform abstraction on Fuchsia: page size, process termination, VMAR/VMO mapping, page release, mutexes, time, CPU count, randomness, and logging.

## Important APIs/data structures
It defines `getPageSize`, `die`, `map`, `unmap`, `setMemoryPermission`, `releasePagesToOS`, `getEnv`, `HybridMutex` methods, `getMonotonicTime`, `getNumberOfCPUs`, `getThreadID`, `getRandom`, `outputRaw`, and `setAbortMessage`. `MapPlatformData` carries VMAR/VMO handles and sizes.

## Control flow
`map` allocates VMARs for no-access reservations, creates or resizes VMOs for committed mappings, maps with requested permissions, optionally precommits, and tracks handles in platform data. `unmap` destroys whole VMARs for `UNMAP_ALL` or unmaps ranges and clears stored handles. Mutex operations delegate to `sync_mutex_t`.

## Dependencies
It is gated by `SCUDO_FUCHSIA` and depends on Zircon syscalls, sanitizer logging, `common.h`, `mutex.h`, and `string_utils.h`.

## Integration points
This file backs the legacy `map` API used by `MemMapDefault` and any allocator code still using the old platform abstraction. It also supplies `HybridMutex` behavior on Fuchsia.

## Risks
VMAR/VMO handle ownership is delicate; failure to close or reset handles leaks kernel resources. `getThreadID` returns 0, reducing diagnostic precision. Mismatched `MapPlatformData` and address ranges can break protection/release calls.

## Test/build signals
Fuchsia-only builds, VMAR/VMO mapping tests, allocator initialization, and page-release tests are the key signals.
