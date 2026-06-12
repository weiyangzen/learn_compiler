# Research: sources/linux/include/linux/text-patching.h

## Purpose
Provides the generic text patching include wrapper and a fallback `text_poke_copy()` implementation.

## Important APIs/Data Structures
The main symbol is `text_poke_copy(void *dst, const void *src, size_t len)`, defined only when the architecture has not provided it through `asm/text-patching.h`.

## Control Flow
Architecture-specific text patching is included first. If no specialized copy helper exists, the generic fallback delegates to `memcpy()`.

## Dependencies
The header depends on `asm/text-patching.h` and the surrounding include environment for `memcpy()` and `size_t`.

## Integration Points
Runtime code modification, alternative instruction patching, static keys, or ftrace-like mechanisms may include this wrapper to get an architecture implementation or a basic copy fallback.

## Risks
Plain `memcpy()` is only appropriate where architecture text-patching constraints do not require cache synchronization, permission changes, or atomic instruction replacement. Architecture headers should override when needed.

## Test/Build Signals
Build each architecture’s text patching configuration. Runtime patching tests should confirm instruction updates are visible and safe; generic fallback coverage is mostly compile-time.
