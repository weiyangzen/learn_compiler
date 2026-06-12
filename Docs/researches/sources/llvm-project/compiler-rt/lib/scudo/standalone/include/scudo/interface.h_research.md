# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/include/scudo/interface.h

## Purpose
`interface.h` declares Scudo’s public C interface for default options, allocation hooks, stats printing, chunk iteration callbacks, MTE error diagnostics, metadata address accessors, and mallopt-style constants.

## Important APIs/data structures
Weak hooks include `__scudo_default_options`, `__scudo_allocate_hook`, `__scudo_deallocate_hook`, and realloc-specific hooks. Public functions include `__scudo_print_stats`, `__scudo_get_error_info`, `__scudo_get_stack_depot_addr/size`, `__scudo_get_region_info_addr/size`, and `__scudo_get_ring_buffer_addr/size`. Diagnostic types are `scudo_error_type`, `scudo_error_report`, and `scudo_error_info`.

## Control flow
The header only declares interfaces. Runtime callers provide buffers copied from a crashing process to `__scudo_get_error_info`, which fills up to three reports in probability order.

## Dependencies
It depends only on standard `stddef.h` and `stdint.h`, keeping the ABI C-compatible.

## Integration points
Allocator wrappers implement these exported APIs by calling `Allocator` methods in `combined.h`. Android crash dump tooling can consume stack depot, region info, ring buffer, memory, and tag snapshots.

## Risks
The comments explicitly state the error-info ABI is unstable and requires matching Scudo versions between crashed and analyzing processes. Passing untagged fault addresses or insufficient memory/tag snapshots reduces diagnostic accuracy.

## Test/build signals
ABI compilation from C and C++ consumers, wrapper export tests, crash-diagnostic fuzzing, and mallopt option tests validate this interface.
