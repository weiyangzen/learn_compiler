# Research: sources/linux/tools/include/linux/kasan-tags.h

## Purpose
Defines KASAN pointer tag constants for tools code.

## Important APIs/data structures
`KASAN_TAG_KERNEL`, `KASAN_TAG_INVALID`, `KASAN_TAG_MAX`, and config-dependent `KASAN_TAG_MIN`.

## Control flow
Preprocessor chooses a higher random tag minimum for hardware tag KASAN and zero otherwise.

## Dependencies
Standalone guarded header with optional `CONFIG_KASAN_HW_TAGS`.

## Integration points
Used by code that needs to parse or preserve kernel KASAN tag values in tools builds.

## Risks
Constants do not implement tagging behavior; they only mirror numeric ranges.

## Test/build signals
Compile config variants and assert min/max values.
