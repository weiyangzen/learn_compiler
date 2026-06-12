# Research: sources/gcc/libitm/util.cc

## Purpose
Provides common runtime utilities for error reporting and memory allocation.

## Important APIs/Data Structures
Implements `GTM_error`, `GTM_fatal`, `xmalloc`, `xcalloc`, and `xrealloc`, with shared formatter `gtm_verror`.

## Control Flow
Errors print a `libitm:` prefix to `stderr`; fatal errors exit the process. Allocation helpers either return memory or terminate with a descriptive message, optionally using `posix_memalign` for cacheline-separated storage.

## Dependencies
Depends on `libitm_i.h`, stdio/varargs, `HW_CACHELINE_SIZE`, and `HAVE_POSIX_MEMALIGN`.

## Integration Points
Used pervasively across containers, method groups, and internal state allocation. The cacheline-aware path matters for structures like orecs and thread-shared state.

## Risks
These helpers make OOM fatal by design, so callers cannot recover. `xcalloc`/`xrealloc` note TODOs around better cacheline-isolated allocation behavior.

## Test/Build Signals
No direct tests. Stability is inferred from the fact that nearly every runtime file in this subset allocates through these helpers.
