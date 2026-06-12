# Research: sources/gcc/libsanitizer/asan/asan_interface_internal.h

## Purpose
Declares the internal C ABI that instrumented code and adjacent sanitizer components use to call into the ASan runtime. This is the concrete interface contract behind the higher-level public ASan API.

## Important APIs/data structures
- `__asan_init`, `__asan_version_mismatch_check`: startup and ABI compatibility hooks.
- `struct __asan_global_source_location` and `struct __asan_global`: metadata layout emitted by instrumented compilers for globals.
- Global registration hooks: `__asan_register_globals`, `__asan_unregister_globals`, image/ELF variants.
- Shadow and poisoning APIs: `__asan_set_shadow_*`, `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `__asan_address_is_poisoned`, `__asan_region_is_poisoned`.
- Access instrumentation hooks: `__asan_load*`, `__asan_store*`, `_noabort` variants, and experiment-tagged `_exp_` variants.
- Report/query APIs: `__asan_report_error`, `__asan_get_report_*`, `__asan_describe_address`, `__asan_locate_address`.
- Misc runtime helpers: `__asan_memcpy`, `__asan_poison_cxx_array_cookie`, container/intra-object hooks, `__asan_handle_vfork`, `__asan_update_allocation_context`.
- Globals: `__asan_shadow_memory_dynamic_address`, `__asan_option_detect_stack_use_after_return`, `__asan_test_only_reported_buggy_pointer`.

## Control flow
This file is declarative, but it defines how instrumented binaries drive the runtime. Compiler-inserted checks call the `__asan_load*`/`store*` family on each protected access; global constructors/destructors use the registration APIs; no-return edges call `__asan_handle_no_return`; runtime diagnostics query the current report state via `__asan_get_report_*`.

## Dependencies
- `sanitizer_internal_defs.h` for interface attributes and primitive types.
- `asan_init_version.h` for the versioned mismatch symbol naming.
- Implementations distributed across ASan runtime source files.

## Integration points
- Directly consumed by compiler-generated instrumentation.
- Shared by internal ASan sources and other sanitizers that need selected helpers such as fiber-switch or unaligned-access support.
- Struct layout for `__asan_global` is an ABI boundary with GCC/Clang instrumentation.

## Risks
- Any field or signature change is ABI-breaking for already-instrumented objects.
- The header mixes stable runtime APIs with internal/testing globals, so accidental changes can ripple into toolchain compatibility problems.
- Many declarations are platform-conditional in implementation but unconditional in the interface, increasing the chance of stub/coverage mismatches.

## Test/build signals
- Linker/loader mismatch failures around `__asan_version_mismatch_check` are explicit compatibility signals.
- Successful execution of instrumented binaries requires this header to stay synchronized with compiler-emitted calls and runtime exports.
