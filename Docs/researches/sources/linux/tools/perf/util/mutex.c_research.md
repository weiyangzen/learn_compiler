# Research: sources/linux/tools/perf/util/mutex.c

## Purpose
`mutex.c` provides perf wrappers around pthread mutexes and condition variables. The wrappers centralize initialization variants, optional error-checking attributes, process-shared configuration, and error reporting through perf's debug/logging layer.

## Important APIs/data structures
The implementation backs the `struct mutex` and `struct cond` wrappers declared in `mutex.h`. Public functions include `mutex_init`, `mutex_init_pshared`, `mutex_init_recursive`, `mutex_destroy`, `mutex_lock`, `mutex_unlock`, `mutex_trylock`, `cond_init`, `cond_init_pshared`, `cond_destroy`, `cond_wait`, `cond_signal`, and `cond_broadcast`. Internal `check_err` prints pthread error names using `str_error_r`.

## Control flow
Initialization goes through `__mutex_init` or `__cond_init`, sets attributes, initializes the pthread object, and destroys the temporary attribute object. Mutex initialization uses `PTHREAD_MUTEX_ERRORCHECK` in non-`NDEBUG` builds and `PTHREAD_MUTEX_RECURSIVE` for recursive locks. Locking and condition functions simply call pthread APIs and report nonzero errors.

## Dependencies
It depends on `pthread`, perf `debug.h`, Linux string helpers, and errno. Thread-safety annotations are declared in the header but not enforced by this C file.

## Integration points
Any perf utility component that wants a consistent lock abstraction can use these wrappers instead of raw pthread calls. Process-shared initialization supports shared-memory synchronization cases.

## Risks
Most functions only log errors; they do not abort or propagate failure to callers. A failed init can leave a partially initialized object that later calls still use. `mutex_trylock` collapses unexpected errors into `false`, so callers cannot distinguish busy from failure without log inspection.

## Test/build signals
Threaded perf tests, sanitizer/TSAN runs, and debug builds are useful signals. Tests should cover recursive locking, process-shared initialization where supported, condition wait/signal behavior, and error-checking behavior in non-`NDEBUG` builds.
