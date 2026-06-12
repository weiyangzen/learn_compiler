# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/backtrace_linux_libc.cpp

## Purpose
This file implements optional Linux libc-based backtrace collection and printing for GWP-ASan.

## Important APIs/Data Structures
It provides local `Backtrace`, `SegvBacktrace`, and `PrintBacktrace` functions, exposed through the three `gwp_asan::backtrace` getter APIs. It uses libc `backtrace()` and `backtrace_symbols()`.

## Control Flow
Allocation and SEGV backtrace collection reinterpret the uintptr buffer as a `void **` and fill it through libc. Printing handles empty traces specially, resolves symbols with `backtrace_symbols()`, prints either symbol strings or raw pointers, then frees the symbol array.

## Dependencies
It depends on execinfo/libc backtrace support, `optional/backtrace.h`, `optional/printf.h`, `options.h`, and GWP-ASan definitions.

## Integration Points
The CMake file builds this into `RTGwpAsanBacktraceLibc`. Supporting allocators can use it as a ready-made `Options::Backtrace` provider and optional report printer.

## Risks
`backtrace_symbols()` can allocate, so allocator recursion protection is essential. Symbol format differs from sanitizer-common output and may require `scripts/symbolize.sh` for offline conversion.

## Test/Build Signals
Backtrace tests indirectly validate callback behavior when this provider is linked. Build success requires libc platforms with `<execinfo.h>`.
