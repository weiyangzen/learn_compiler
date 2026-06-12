# Research: sources/linux/scripts/Makefile.kasan

## Purpose
`Makefile.kasan` defines compiler and Rust flags for Kernel Address Sanitizer modes.

## Important APIs/data structures
It exports `CFLAGS_KASAN`, `CFLAGS_KASAN_NOSANITIZE`, and `RUSTFLAGS_KASAN`. Helper macros include `cc-param`, `rustc-param`, and `check-args`.

## Control flow
The file selects generic or software tag sanitizer modes, configures shadow offsets, stack instrumentation, inline/call thresholds, memory intrinsic instrumentation, and filters LLVM parameters through compiler support probes.

## Dependencies
It depends on KASAN configuration symbols, compiler support for sanitizer flags, `CONFIG_KASAN_SHADOW_OFFSET`, and Rust being enabled before Rust flag probing.

## Integration points
`Makefile.lib` applies these flags to kernel objects according to `KASAN_SANITIZE` controls.

## Risks
Compiler support varies significantly between GCC, Clang, and Rust. Incorrect nosanitize flags can allow instrumented memory intrinsics into uninstrumented code.

## Test/build signals
Compile commands for instrumented objects should include selected KASAN flags, while explicitly disabled objects should receive `CFLAGS_KASAN_NOSANITIZE`.
