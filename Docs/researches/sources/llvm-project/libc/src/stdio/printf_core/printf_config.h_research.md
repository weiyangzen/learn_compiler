# Research: sources/llvm-project/libc/src/stdio/printf_core/printf_config.h

## Purpose

`printf_config.h` centralizes compile-time switches for printf-core behavior. It controls whether conversion functions are emitted inline or as modular declarations.

## Important APIs/data structures

The significant macros are `LIBC_PRINTF_MODULE_DECL`, `LIBC_PRINTF_MODULE`, and `LIBC_PRINTF_DEFINE_MODULES` behavior driven by configuration such as modular printf builds.

## Control flow

There is no runtime control flow. Preprocessor definitions determine whether converter bodies are inline in headers or declared for separate module instantiation.

## Dependencies

It depends only on compile-time configuration macros supplied by the libc build.

## Integration points

Every printf-core parser, converter, and entrypoint includes or indirectly depends on this configuration contract to decide module shape.

## Risks

Risks include ODR/linkage errors when module declaration macros disagree across translation units, and missing converter symbols in modular builds.

## Test/build signals

Build signals are successful printf builds in normal and modular configurations. Test signals are the same formatting behavior across both configurations.
