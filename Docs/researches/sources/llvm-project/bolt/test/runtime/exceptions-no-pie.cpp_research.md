# Research: sources/llvm-project/bolt/test/runtime/exceptions-no-pie.cpp

## Purpose
This C++ runtime test verifies BOLT preserves exception handling in a non-PIE executable optimized with full, non-lite processing.

## Important APIs/data structures
It defines `ValIsZero`, `dummy(int)`, and `main`. `dummy` throws either `ValIsZero` for zero or `std::out_of_range` for negative values; positive values are accepted.

## Control flow
`main` requires one argument, converts it with `std::strtol`, calls `dummy`, catches specific exceptions, prints a diagnostic, and returns nonzero on handled failures.

## Dependencies
The test uses `%clangxx -no-pie`, the C++ runtime, `llvm-bolt -lite=false`, lit `not`, and `FileCheck`.

## Integration points
It tests BOLT's EH metadata rewriting for non-PIE binaries, including thrown standard exceptions and a custom thrown type.

## Risks
Broken unwind tables or LSDA rewriting would crash, miss catches, or produce wrong diagnostics. The no-argument path intentionally expects an uncaught exception crash.

## Test/build signals
The bolted binary must fail with the expected uncaught argument message, fail gracefully for `-1` and `0`, and print `Good value` for `1`.
