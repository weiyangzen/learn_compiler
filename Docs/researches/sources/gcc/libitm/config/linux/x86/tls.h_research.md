# Research: sources/gcc/libitm/config/linux/x86/tls.h

## Purpose
Provides a fast x86/x86_64 glibc-specific TLS implementation for libitm by storing thread state directly in reserved TCB slots instead of using ordinary `__thread` variables. This is a performance optimization for extremely hot runtime lookups.

## Important APIs/Data Structures
Defines `HAVE_ARCH_GTM_THREAD` and `HAVE_ARCH_GTM_THREAD_DISP` for glibc 2.10+, then overrides `gtm_thr`, `set_gtm_thr`, `abi_disp`, and `set_abi_disp`. The implementation uses architecture- and ABI-specific `SEG_READ`, `SEG_WRITE`, `SEG_DECODE_READ`, and `SEG_ENCODE_WRITE` macros to access and optionally encode pointers in `%fs` or `%gs` slots.

## Control Flow
At preprocess time it decides whether the fast-path implementation is available. At runtime the accessors perform a few inline assembly moves, and for the dispatch pointer they apply the same xor/rotate encoding that glibc uses for protected TCB values before returning or storing the pointer.

## Dependencies
Depends on glibc version macros, x86 segment-based TLS layout, and the fallback declarations in `config/generic/tls.h`. Nearly every libitm runtime path that asks for the current thread or dispatch object can flow through these helpers on supported x86 Linux systems.

## Integration Points
This header specializes the generic TLS interface used by `beginend.cc`, allocation wrappers, barrier dispatchers, and other runtime code. It is tightly coupled to glibc’s reserved transactional-memory TCB words and therefore to the process ABI rather than just compiler behavior.

## Risks
This is intentionally implementation-specific to glibc internals, so ABI drift in glibc would be a major compatibility risk. The encoded dispatch-pointer handling is also subtle; getting the xor/rotate sequence wrong would produce non-obvious crashes from apparently valid TLS reads.

## Test/Build Signals
Builds on x86 glibc 2.10+ should select these accessors instead of the generic TLS object. Runtime tests should cover ordinary transactions, nested transactions, and dispatch switching, because all of them rely on correct fast TLS reads and writes.
