# Research: sources/llvm-project/libcxx/include/__format/format_args.h

## Purpose
This header defines `basic_format_args`, the lightweight read-only view over a `__format_arg_store`. It provides runtime indexed access to erased formatting arguments.

## Important APIs/Data Structures
- `basic_format_args<Context>` stores the argument count and either packed values/type bits or a pointer to an array of `basic_format_arg`.
- The converting constructor from `__format_arg_store<Context, Args...>` captures the chosen storage representation.
- `get(size_t)` returns the requested `basic_format_arg` or an empty argument when out of range.
- `__size()` reports the stored argument count for parse-context initialization.
- A deduction guide maps `__format_arg_store` to `basic_format_args<Context>`.

## Control Flow
Construction inspects the argument count at compile time. Small stores copy a value pointer and packed type word; larger stores copy the pointer to full argument objects. Lookup checks the requested index against `__size_`, reconstructs a `basic_format_arg` from packed tag and value when appropriate, or returns the prebuilt argument from the unpacked array.

## Dependencies
The header depends on `format_arg.h`, `format_arg_store.h`, libc++ config, size types, and `uint64_t`.

## Integration Points
`format_args` and `wformat_args` aliases in `format_functions.h` specialize this template for the standard contexts. `basic_format_context::arg` delegates to `basic_format_args::get`, and the core formatter loop uses `__size()` to set parse-context bounds.

## Risks
`basic_format_args` is a view; it assumes the backing `__format_arg_store` remains alive during formatting. Packed reconstruction must stay aligned with the tag layout in `format_arg.h`. Out-of-range lookup intentionally returns an empty argument, so callers must translate that to diagnostics where required.

## Test/Build Signals
Tests should exercise empty stores, packed and unpacked argument counts, out-of-range `get`, deduction guides, and integration through `vformat_to` with dynamic indexes.
