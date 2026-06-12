# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_interceptors.cpp

## Purpose
Implements MemProf libc and pthread interceptors beyond malloc replacement. It wires sanitizer_common interceptor templates to MemProf read/write range recording and keeps thread metadata synchronized.

## Important APIs/Data Structures
Important APIs include `MaybeRealStrnlen`, `SetThreadName`, `OnExit`, common interceptor macro bindings, syscall range macros, `ThreadStartParam`, `memprof_thread_start`, interceptors for `pthread_create`, `pthread_join`, string functions (`strcat`, `strncat`, `strcpy`, `strdup`, `__strdup`, `strncpy`), numeric parsing (`strtol`, `atoi`, `atol`, `strtoll`, `atoll`), and `InitializeMemprofInterceptors`.

## Control Flow
Common interceptors call `MEMPROF_READ_RANGE` and `MEMPROF_WRITE_RANGE` so instrumented memory accesses inside library calls are represented. `pthread_create` captures the parent stack, starts the real thread on a wrapper, creates a `MemprofThread`, publishes it to the child, and waits until registration is complete. String interceptors validate ranges and delegate to real libc functions or MemProf allocation for strdup.

## Dependencies
Depends on MemProf allocator, mapping, stack, stats, thread APIs, sanitizer libc/posix helpers, common interceptor include files, and pthread internal function declarations.

## Integration Points
Integrates with runtime initialization via `ENSURE_MEMPROF_INITED`, with the thread registry through `MemprofThread::Create` and `SetCurrentThread`, with memory access counters through range macros, and with platform-specific interceptors through `InitializePlatformInterceptors`.

## Risks
Risks include recursion during initialization, missing range accounting for unhandled libc calls, races in parent-child thread publication, incorrect string length handling, and divergence from sanitizer_common interceptor macro contracts.

## Test/Build Signals
Build signals include `InitializeCommonInterceptors`, syscall interceptor inclusion, and pthread availability. Tests should cover pthread creation/join, thread names, each custom string/parser interceptor, strdup allocation tracking, and initialization recursion paths.

