# Research: sources/llvm-project/compiler-rt/include/sanitizer/common_interface_defs.h

## Purpose

This header defines the common public C ABI shared by sanitizer runtimes. It is the base interface used by clients, runtimes, debuggers, fuzzers, container libraries, and other sanitizer-specific public headers to control report routing, symbolize addresses, annotate memory, expose interceptor hooks, and coordinate special execution modes such as sandboxing and fiber switching.

## Important APIs/Data Structures

- `SANITIZER_CDECL` fixes the public calling convention, using `__cdecl` on Windows and an empty definition elsewhere.
- `__sanitizer_sandbox_arguments` carries sandbox-related coverage settings: `coverage_sandboxed`, `coverage_fd`, and `coverage_max_block_size`.
- Report APIs: `__sanitizer_set_report_path`, `__sanitizer_set_report_fd`, and `__sanitizer_get_report_path` configure and inspect where sanitizer reports are written.
- Sandbox and reporting callbacks: `__sanitizer_sandbox_on_notify`, `__sanitizer_report_error_summary`, `__sanitizer_acquire_crash_state`, and `__sanitizer_set_death_callback`.
- Unaligned memory helpers: `__sanitizer_unaligned_load16/32/64` and `__sanitizer_unaligned_store16/32/64`.
- Container annotation APIs: `__sanitizer_annotate_contiguous_container`, `__sanitizer_annotate_double_ended_contiguous_container`, `__sanitizer_copy_contiguous_container_annotations`, verification helpers, and bad-address finders.
- Debug and symbolization APIs: `__sanitizer_print_stack_trace`, `__sanitizer_symbolize_pc`, `__sanitizer_symbolize_global`, and `__sanitizer_return_address`.
- Weak interceptor hooks expose selected libc comparison/search operations to tools: `memcmp`, `strncmp`, `strncasecmp`, `strcmp`, `strcasecmp`, `strstr`, `strcasestr`, and `memmem`.
- Runtime diagnostics and execution coordination include `__sanitizer_print_memory_profile`, `__sanitizer_start_switch_fiber`, `__sanitizer_finish_switch_fiber`, and `__sanitizer_get_module_and_offset_for_pc`.

## Control Flow

The header contains declarations and inline no-op fallbacks, not executable control flow. Its intended runtime flow is caller-driven:

1. Clients configure report output or sandbox coverage before sanitizer errors occur.
2. Instrumented code and libraries call annotation helpers when container boundaries or memory annotations change.
3. Sanitizer runtimes call crash-state, error-summary, symbolization, death-callback, and weak-hook entry points during reporting or interception.
4. Fiber libraries call `__sanitizer_start_switch_fiber` before switching stacks and `__sanitizer_finish_switch_fiber` after landing on the new stack.

When `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__` is defined, container annotation and verification APIs become internal-linkage inline stubs that either do nothing, return success, or return `NULL`. That keeps client code buildable while disabling the container-overflow instrumentation surface.

## Dependencies

The header depends only on `<stddef.h>` and `<stdint.h>`. It is C-compatible and wraps declarations in `extern "C"` for C++ consumers. It also depends on compiler builtins for `__sanitizer_return_address` on non-MSVC or Clang builds, and on `_ReturnAddress` plus an intrinsic pragma for MSVC-style builds.

## Integration Points

This is the shared ABI base for other sanitizer public headers, including coverage, DFSan, and HWASan interfaces in this work item. Runtime implementations elsewhere in compiler-rt must provide the declared symbols, while client libraries can include this file to use stable sanitizer controls without depending on runtime internals. Standard-library and custom-container implementations integrate through the container annotation APIs, fuzzers integrate through weak libc hooks, and custom schedulers/fiber libraries integrate through the fiber switch APIs.

## Risks

- These declarations are ABI-sensitive. Changing signatures, return types, calling convention, or C linkage can break external clients and sanitizer runtimes.
- Container annotation contracts are strict about pointer ordering and container state. Incorrect calls can hide real bugs, create false positives, or poison unrelated memory.
- The disabled-container-overflow branch changes behavior to no-op stubs, so tests must account for builds with and without `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`.
- Weak hooks expose raw pointers and results from intercepted libc calls; misuse can add overhead or unsafe behavior during sanitizer interception.
- Fiber switching APIs require paired start/finish calls and careful handling of fake stacks, especially with stack-use-after-return detection.

## Test/Build Signals

- The include guard is `SANITIZER_COMMON_INTERFACE_DEFS_H`.
- A basic C and C++ header compile test should include this header and verify that the declarations are visible with C linkage in C++.
- Builds should exercise both Windows and non-Windows calling-convention branches if ABI coverage matters.
- Builds with `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__` should compile container users without requiring runtime container annotation symbols.
- Runtime tests should cover report routing, symbolization buffer behavior, container annotation correctness, weak-hook invocation, and fiber switch pairing through sanitizer-specific test suites.
