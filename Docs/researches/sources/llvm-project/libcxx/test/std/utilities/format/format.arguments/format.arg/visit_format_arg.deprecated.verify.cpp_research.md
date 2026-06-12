# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.arg/visit_format_arg.deprecated.verify.cpp

## Purpose
This verify test checks that `std::visit_format_arg` is deprecated in C++26 and emits the expected warning.

## Important APIs/Data Structures
The central API is the free function `std::visit_format_arg`. It uses `std::basic_format_context<CharT*, CharT>`, `std::make_format_args`, and `std::basic_format_args`.

## Control Flow
The helper creates a one-argument format store, retrieves the first argument, and calls `std::visit_format_arg` with a trivial lambda. The call line is annotated with an expected warning about deprecation.

## Dependencies
The file includes `<format>`, `<tuple>`, and `test_macros.h`. It is C++26-only and skips a GCC always-inline issue.

## Integration Points
This test marks the transition from the deprecated free visitor to the C++26 member `basic_format_arg::visit`. It preserves diagnostic coverage while `visit_format_arg.pass.cpp` still tests behavior with warnings disabled.

## Risks
Warning spelling, diagnostic attachment location, or deprecation gating can drift. The test is intentionally diagnostic-sensitive and may need updates if libc++ changes its deprecation message format.

## Test/Build Signals
Success means the expected deprecation warning is produced for `char` and conditionally `wchar_t`. Missing or extra diagnostics fail the verify run.
