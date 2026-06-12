# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/options_parser.h

## Purpose
This header declares the optional GWP-ASan options parser API and weak default-options hook.

## Important APIs/Data Structures
It declares `gwp_asan::options::initOptions()`, `initOptions(const char *)`, `getOptions()`, and weak C symbol `__gwp_asan_default_options()`.

## Control Flow
Clients call an `initOptions` overload before reading `getOptions()`. The no-string overload reads `GWP_ASAN_OPTIONS`; the string overload parses caller-provided options after weak defaults.

## Dependencies
It depends on `optional/printf.h` for warning output and `options.h` for the `Options` structure.

## Integration Points
Allocator runtimes can expose `__gwp_asan_default_options()` to provide process defaults and use this parser to populate `Options` before calling `GuardedPoolAllocator::init()`.

## Risks
`getOptions()` assumes initialization by convention. Weak-symbol behavior is platform/linker dependent but standard for this compiler-rt environment.

## Test/Build Signals
Options unit tests validate string parsing, defaults, and invalid enabled configurations.
