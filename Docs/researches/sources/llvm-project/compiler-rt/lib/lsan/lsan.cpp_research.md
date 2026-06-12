# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan.cpp

## Purpose

`lsan.cpp` implements standalone LeakSanitizer runtime initialization, default flag setup, stack unwinding integration, and the public stack-printing interface.

## Important APIs and Data Structures

Global state includes `lsan_inited` and `lsan_init_is_running`. Important functions are `__lsan_init`, `InitializeFlags`, `WordIsPoisoned`, `BufferedStackTrace::UnwindImpl`, and `__sanitizer_print_stack_trace`.

## Control Flow

`__lsan_init` guards against recursive/double initialization, sets the tool name, caches the binary name, applies security workaround initialization, parses flags from defaults, `__lsan_default_options`, and `LSAN_OPTIONS`, initializes platform and common leak detection, initializes the allocator, malloc replacement, interceptors, thread registry, signal handlers, main thread, at-exit leak checking, fork handlers, and coverage. It then marks the runtime initialized.

## Dependencies

The file depends on LSan allocator/common/thread headers, sanitizer flag parsing, common flags, internal interfaces, signal handling, coverage, and platform-specific initialization declared elsewhere.

## Integration Points

Allocator wrappers and interceptors rely on `ENSURE_LSAN_INITED`. Stack unwinding uses the current LSan thread's stack bounds. Common LSan leak detection calls `WordIsPoisoned`, which is always false for standalone LSan.

## Risks

Initialization order is critical: interceptors and malloc replacement must not recurse into unfinished initialization. Flag defaults set behavior such as `detect_leaks`, `exitcode`, and TLS interception. Incorrect stack bounds can degrade unwinding.

## Test/Build Signals

Signals include successful standalone LSan startup, parsed `LSAN_OPTIONS`, installed at-exit leak checks, functioning malloc interception, reliable stack traces, and `__sanitizer_print_stack_trace` output.
