# Research: sources/llvm-project/compiler-rt/include/sanitizer/lsan_interface.h

## Purpose
This header is the public C/C++ interface for LeakSanitizer in LLVM compiler-rt. It exposes the supported hooks that application code, tests, and embedders use to suppress intentional leaks, add extra leak-check roots, run leak checks explicitly, and provide binary-local default options or suppressions.

## Important APIs/Data Structures
The API surface is procedural, with one small C++ helper:

- `__lsan_disable()` and `__lsan_enable()` bracket allocations that should be treated as non-leaks. The header documents that these pairs may be nested.
- `__lsan_ignore_object(const void *p)` marks the heap object containing `p` as a non-leak.
- `__lsan_register_root_region(const void *p, size_t size)` and `__lsan_unregister_root_region(const void *p, size_t size)` add and remove memory ranges that LSan scans as live-pointer sources.
- `__lsan_do_leak_check()` performs the fatal-style one-shot leak check normally done at process exit.
- `__lsan_do_recoverable_leak_check()` performs a repeatable non-fatal leak check and returns whether leaks were found.
- `__lsan_is_turned_off()`, `__lsan_default_options()`, and `__lsan_default_suppressions()` are optional user-provided hooks for disabling LSan and supplying default configuration.
- `__lsan::ScopedDisabler` is a C++ RAII class that disables LSan in its constructor and re-enables it in its destructor.

The header itself defines no leak graph data structures. It declares ABI entry points that operate on runtime-owned allocation metadata, root-region state, suppression state, and leak-check lifecycle state.

## Control Flow
Typical suppression flow begins with `__lsan_disable()`, performs allocations that should not be reported, and then calls `__lsan_enable()`. In C++, `ScopedDisabler` provides the same flow over a lexical scope and is safer around early returns.

Root-region flow requires exact pairing: a region registered through `__lsan_register_root_region()` must later be unregistered with the same pointer and size. During leak checking, LSan treats registered regions as additional places to search for pointers to heap objects, while skipping inaccessible memory inside such regions.

Explicit checking has two distinct flows. `__lsan_do_leak_check()` moves the normal end-of-process leak check to its first call site, can terminate the process depending on runtime flags, and makes later fatal leak checks inert. `__lsan_do_recoverable_leak_check()` can be called repeatedly, may print reports, returns a nonzero leak status, and does not affect the end-of-process or one-shot leak-check path.

## Dependencies
The file includes `<sanitizer/common_interface_defs.h>` for shared sanitizer ABI definitions, especially `SANITIZER_CDECL` and type support such as `size_t`. The declarations depend on the LeakSanitizer runtime for implementation. The optional hooks depend on link-time symbol interposition: user code may provide definitions that the runtime discovers and calls.

## Integration Points
This header integrates with code that needs to shape leak-detection policy without depending on internal LSan headers:

- Custom runtimes and allocators can register stable memory mappings that contain live heap pointers.
- Shutdown code can call `__lsan_do_leak_check()` before teardown-only allocations create noisy leak reports.
- Long-running services and tests can use `__lsan_do_recoverable_leak_check()` for periodic or assertion-style checks without exiting.
- Libraries with known intentional process-lifetime allocations can use disable scopes or `__lsan_ignore_object()`.
- Build owners can provide `__lsan_default_options()` and `__lsan_default_suppressions()` to keep sanitizer configuration close to the binary.

## Risks
The main risks are false negatives from overly broad suppression. Unbalanced disable/enable pairs, excessive `__lsan_ignore_object()` use, or registering large pointer-rich root regions can hide real leaks.

Root-region lifetime is another risk. The unregister call must use exactly the same pointer and size, and the comments state that the implementation is not optimized for many dynamic regions. Code that churns root registrations or registers broad changing mappings can add overhead and make leak results harder to interpret.

The `__lsan_is_turned_off()` hook is explicitly constrained to a constant return value. Treating it as a dynamic policy callback would be outside the supported contract.

## Test/Build Signals
The header is C-compatible through `extern "C"` and adds C++ convenience only when compiled as C++. A successful consumer build must see `common_interface_defs.h` and link with an LSan-capable runtime for the declared symbols.

Useful validation signals are integration tests rather than unit tests: nested disable scopes should suppress only intended allocations, root-region registration should make otherwise leaked objects reachable, fatal leak checks should run only once, recoverable checks should be repeatable, and optional default option/suppression hooks should be honored when user code defines them.
