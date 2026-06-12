# Research: sources/llvm-project/cross-project-tests/veclib/lit.local.cfg

## Purpose

`veclib/lit.local.cfg` disables vector-library codegen tests unless clang is available.

## Important APIs/Data Structures

- `config.available_features` is checked for `clang`.
- `config.unsupported` controls local directory execution.

## Control Flow

Lit evaluates the feature check when entering the directory. Without clang, all veclib tests are marked unsupported.

## Dependencies

The file depends on parent lit configuration adding `clang` after tool discovery. Test files add target-specific requirements such as AArch64 target registration.

## Integration Points

It gates tests such as `veclib-sincos.c`, which compile loops with `-fveclib` and validate generated vector library calls.

## Risks

The gate does not validate a specific target backend or vector library option; those failures surface at individual test level.

## Test/Build Signals

No clang means directory skip. With clang, lit should collect C tests and let their `REQUIRES` lines and RUN commands drive execution.
