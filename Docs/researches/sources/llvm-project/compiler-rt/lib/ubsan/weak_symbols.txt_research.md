# Research: sources/llvm-project/compiler-rt/lib/ubsan/weak_symbols.txt

## Purpose

`weak_symbols.txt` records weak UBSan symbols for platforms/build steps that need an explicit weak-symbol list.

## Important APIs and Data Structures

The file lists `___ubsan_default_options` and `___ubsan_default_suppressions` with the platform-specific leading underscores used by the consuming format.

## Control Flow

Build tooling consumes the text file while constructing symbol exports or weak references, allowing user code to override default options and suppressions.

## Dependencies

It depends on the weak hook declarations in `ubsan_flags.h` and definitions/defaults in the runtime.

## Integration Points

It participates in compiler-rt runtime packaging, especially where weak symbols need explicit metadata outside the C++ source.

## Risks

Name spelling and underscore decoration are platform-sensitive. Removing these symbols would prevent user overrides from being linked as intended.

## Test and Build Signals

Build signals are export/weak-symbol processing accepting the file. Runtime signals are user-provided `__ubsan_default_options` or `__ubsan_default_suppressions` overriding the weak defaults.
