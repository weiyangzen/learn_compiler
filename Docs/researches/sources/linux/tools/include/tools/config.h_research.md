# Research: sources/linux/tools/include/tools/config.h

## Purpose

`config.h` provides small Kconfig-style compile-time predicates for Linux tools.

## Important APIs and Data Structures

Important macros are `__ARG_PLACEHOLDER_1`, `__take_second_arg()`, `__is_defined()`, its helper layers, and `IS_BUILTIN(option)`.

## Control Flow

The preprocessor expands a config-like symbol through token pasting. If the symbol is defined to `1`, the placeholder contributes an extra argument and the helper returns true; otherwise the fallback path returns false.

## Dependencies

The header is self-contained and depends only on standard macro expansion behavior.

## Integration Points

Tools code can use `IS_BUILTIN(CONFIG_FOO)`-style checks without pulling in the full kernel configuration machinery.

## Risks

The predicate recognizes the exact defined-to-1 shape; other values or undefined symbols evaluate false. Macro expansion order is subtle and should not be casually refactored.

## Test and Build Signals

Signals include preprocessor tests for undefined, zero, and one-valued symbols, plus tool builds that conditionally compile feature code.
