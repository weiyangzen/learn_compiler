# Research: sources/gcc/libstdc++-v3/src/c++23/stacktrace.cc

## Purpose
This file implements libstdc++’s C++23 `<stacktrace>` runtime hooks when stacktrace support is enabled. It bridges `std::stacktrace` internals to the external backtrace library and C++ ABI demangling support.

## Important APIs/Data Structures
- External C hooks `__glibcxx_backtrace_create_state`, `__glibcxx_backtrace_simple`, `__glibcxx_backtrace_pcinfo`, and `__glibcxx_backtrace_syminfo` are the low-level capture and symbol-resolution APIs.
- `demangle` wraps `__cxa_demangle` and returns a heap string suitable for `_Info::_M_set_desc`.
- `stacktrace_entry::_Info::_M_set_file`, `_M_set_desc`, and `_M_populate` fill the per-entry metadata lazily.
- `__stacktrace_impl::_S_current` captures the current call stack and skips its own frame plus its caller.

## Control Flow
- `init()` constructs a single backtrace state the first time stacktrace support is used.
- `_M_populate()` first asks `backtrace_pcinfo` for file, line, and function information; if function resolution fails, it falls back to `backtrace_syminfo` for symbol-only data.
- `_S_current()` intentionally disables sibling-call optimization so stack frame counts remain stable, then delegates capture to `backtrace_simple`.

## Dependencies
- Depends on `<stacktrace>`, `<cstdlib>`, C++ ABI demangling, and the external backtrace implementation linked into libstdc++.
- All implementation is gated by `__cpp_lib_stacktrace`, which itself implies hosted support and configure-detected backtrace availability.

## Integration Points
- This file fills in the non-header parts of `std::stacktrace` and `stacktrace_entry` internals.
- Configure-time backtrace support determines whether these symbols are meaningful in a given build.

## Risks
- Initialization is only as thread-safe as the target’s static-local initialization support; the source emits a warning when that support is absent.
- Symbol/file resolution quality depends entirely on the external backtrace backend and debug information availability.
- The implementation intentionally swallows backend errors through `err_handler`, so missing metadata can degrade quietly rather than loudly.

## Test/Build Signals
- Built from the C++23 runtime directory and guarded at compile time by `__cpp_lib_stacktrace`.
- The explicit skip adjustment and no-tail-call attribute are clear behavioral invariants likely covered by stack-depth tests.
