# Research: sources/gcc/libobjc/objc-private/common.h

## Purpose
`objc-private/common.h` provides common internal definitions that every runtime implementation file can include. In practice its main role is conditional debug logging support.

## Important APIs/Data Structures
The header defines the `DEBUG_PRINTF` macro, which expands to `printf` when `DEBUG` is defined and to nothing otherwise. It introduces no structs or exported functions.

## Control Flow
Control flow is purely preprocessor-based: if a translation unit defines `DEBUG` before including this header, debug print calls are compiled in; otherwise they disappear at preprocessing time. The header itself does no runtime work.

## Dependencies
When debugging is enabled it depends on `<stdio.h>` for `printf`. Otherwise it is effectively dependency-free aside from the include guard.

## Integration Points
Many listed `.c` files include this header and scatter `DEBUG_PRINTF` calls through bootstrap, class-loading, and hash-expansion paths. It is therefore the common switch that enables lightweight trace output across the runtime without changing functional code.

## Risks
Because debug logging is macro-based and variadic, format-string mismatches are only checked in the translation units using it. The header also encourages file-local `#define DEBUG 1`, so debug visibility can vary inconsistently between runtime modules.

## Test/Build Signals
Build health is evident when files compile cleanly with and without `DEBUG` defined. Runtime debug traces appearing only in opted-in translation units are the intended signal that the macro gate is functioning.
