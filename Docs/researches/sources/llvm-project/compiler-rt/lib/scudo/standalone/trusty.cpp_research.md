# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/trusty.cpp

## Purpose
Supplies Trusty OS platform implementations for Scudo memory mapping, time, output, environment access, and minimal synchronization stubs.

## Important APIs/Data Structures
Implements `getPageSize`, `die`, `map`, `unmap`, `getEnv`, `HybridMutex` methods, monotonic time accessors, CPU/thread queries, `getRandom`, `outputRaw`, and abort-message handling.

## Control Flow
The file is compiled only under `SCUDO_TRUSTY`. Mapping translates Scudo map flags into Trusty mmap flags, reports non-allowed failures, and unmaps through Trusty syscalls. Mutex functions are no-ops because this Trusty configuration does not support threads.

## Dependencies
Depends on Scudo platform/common/reporting headers, Trusty syscall and mmap flag headers, auxv, time, errno, and libc printf/getenv/abort.

## Integration Points
This is the platform layer consumed by allocator core code when targeting Trusty; it lets generic Scudo code reuse the same map/time/mutex names.

## Risks
Randomness currently returns false, CPU and thread IDs return zero, and permission/release APIs are empty. Those choices are safe only under Trusty assumptions and can weaken entropy or accounting if assumptions change.

## Test/Build Signals
Build signal is `SCUDO_TRUSTY` compilation against Trusty headers. Runtime signals are successful `_trusty_mmap/_trusty_munmap` behavior and allocator operation despite no thread support.
