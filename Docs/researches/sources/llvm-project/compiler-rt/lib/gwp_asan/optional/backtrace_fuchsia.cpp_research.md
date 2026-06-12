# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/backtrace_fuchsia.cpp

## Purpose
This file provides Fuchsia-specific optional backtrace hooks for GWP-ASan.

## Important APIs/Data Structures
It implements `getBacktraceFunction()`, `getPrintBacktraceFunction()`, and `getSegvBacktraceFunction()`. Allocation backtraces use Zircon's `__sanitizer_fast_backtrace`; print and SEGV callbacks return `nullptr`.

## Control Flow
There is no complex flow: the getters return static function pointers or null. Fuchsia does not use the fatal signal handler path represented by the print/SEGV callbacks here.

## Dependencies
It depends on `optional/backtrace.h` and `<zircon/sanitizer.h>`.

## Integration Points
Fuchsia allocator initialization can install the sanitizer-provided fast backtrace into `Options::Backtrace`. Fuchsia signal reporting relies on other crash infrastructure rather than this optional handler.

## Risks
Returning null for print/SEGV hooks is only safe because Fuchsia's optional signal handler is a no-op. Accidentally using these with the POSIX-style handler would violate its non-null assertions.

## Test/Build Signals
Fuchsia-specific builds validate linkage. Fuchsia test instantiation in `harness.cpp` excludes recoverable signal mode.
