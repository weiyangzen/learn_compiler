# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_init.h

## Purpose

`ubsan_init.h` declares the public internal initialization entry points for UBSan runtime modes.

## Important APIs and Data Structures

It declares `InitAsStandalone()`, `InitAsStandaloneIfNecessary()`, and `InitAsPlugin()` in namespace `__ubsan`.

## Control Flow

Startup code or constructors select the appropriate initializer: standalone for the full UBSan runtime, conditional standalone for callers that may run after earlier initialization, or plugin mode when another sanitizer owns common runtime setup.

## Dependencies

The header has minimal dependencies beyond namespace declarations; implementation depends on sanitizer common and UBSan components.

## Integration Points

It is included by standalone constructor/preinit files and any runtime component that needs to force UBSan initialization.

## Risks

Calling the wrong mode can duplicate sanitizer-common initialization or omit standalone services. The function names are internal but still shape runtime startup order.

## Test and Build Signals

Build signals are initializer users compiling. Runtime signals are no double-initialization, handlers seeing initialized flags/suppressions, and plugin mode coexisting with ASan/TSan-style runtimes.
