# Research: sources/llvm-project/libc/src/stdio/printf_core/float_impl.cpp

## Purpose

`float_impl.cpp` provides a tiny linkage anchor for modular printf float support. It defines `__printf_float()` so inline assembly relocations in printf entry points can force the float conversion module to be linked.

## Important APIs/data structures

The only API is the C-linkage function `extern "C" void __printf_float() {}`. The file includes the printf converter header so the float conversion module is part of the relevant build unit.

## Control flow

There is no runtime control flow beyond an empty function body. Its effect is at link time: callers that emit a relocation against `__printf_float` create a dependency on the object containing float conversion code.

## Dependencies

It depends on `src/stdio/printf_core/converter.h` and the build/linker behavior around the `__printf_float` symbol.

## Integration points

It integrates with `printf_main`, `snprintf`, `sprintf`, `vsnprintf`, `vsprintf`, and `vasprintf` modular paths that reference `__printf_float` through inline assembly relocations.

## Risks

The risk is mostly build-system and linker-specific: removing or renaming this symbol can cause modular printf builds to omit float conversion support, while over-linking can increase binary size.

## Test/build signals

Build signals are successful modular printf links with float conversions enabled. Runtime test signals are `%f`, `%e`, `%g`, and `%a` working in modular entrypoints rather than falling through as unsupported conversions.
