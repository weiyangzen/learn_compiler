# Research: sources/llvm-project/compiler-rt/lib/tysan/tysan.cpp

## Purpose
This file implements the TypeSanitizer runtime: shadow type maintenance, alias legality checks, diagnostics, flags, platform initialization, shadow mapping, and the exported instrumentation entry points.

## Important APIs/data structures
Exports include `tysan_set_type_unknown`, `tysan_copy_types`, `__sanitizer_print_stack_trace`, `__tysan_instrument_mem_inst`, `__tysan_check`, `__tysan_instrument_with_shadow_update`, `__tysan_set_shadow_type`, and `__tysan_init`. Key structures are `tysan_type_descriptor`, member/struct descriptors, `Flags`, shadow pointer entries, and negative interior-byte markers.

## Control flow
Memory utilities clear or copy type shadow. Instrumented accesses load the shadow descriptor for an address. If type checking is enabled, `__tysan_instrument_with_shadow_update` fast-paths exact matches, sets unknown shadow on first writes, or calls `__tysan_check_internal` for mismatches and suspicious interior state. The checker resolves negative interior markers back to the object start, tests alias legality by walking descriptor trees and offsets, and reports violations with stack traces if needed. Initialization parses flags, selects platform mapping/VMA, initializes interceptors, maps the shadow region, and marks the runtime initialized.

## Dependencies
It depends on sanitizer common atomics, flags, reporting, symbolization, stack traces, platform early initialization, and the private TySan header/mapping helpers.

## Integration points
Compiler instrumentation calls the exported `__tysan_*` functions. Interceptors call `tysan_set_type_unknown` and `tysan_copy_types`. Lit tests compile programs with `-fsanitize=type`, which links this runtime.

## Risks
Shadow mapping uses direct address arithmetic and must match `tysan_platform.h`. Type descriptor tree traversal and offset handling are subtle; mistakes can cause false positives or missed aliasing violations. Negative interior markers assume pointer-sized shadow slots and correct `PtrShift`. Initialization must run before intercepted allocations rely on shadow state.

## Test/build signals
TySan lit tests should detect type-aliasing violations and correct non-violations. Build signals include successful mapping on supported VMA sizes and exported symbols for instrumentation.
