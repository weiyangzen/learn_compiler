# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_flags.inc

## Purpose

`ubsan_flags.inc` is the X-macro source of UBSan-specific runtime options.

## Important APIs and Data Structures

It requires includers to define `UBSAN_FLAG(Type, Name, DefaultValue, Description)`. Entries define `halt_on_error`, `print_stacktrace`, `suppressions`, `report_error_type`, and `silence_unsigned_overflow`.

## Control Flow

`ubsan_flags.h` includes it to declare fields; `Flags::SetDefaults()` includes it to assign defaults; `RegisterUbsanFlags()` includes it to bind each field to a parser option.

## Dependencies

It depends on the includer-provided `UBSAN_FLAG` macro and sanitizer flag parser conventions for types and description strings.

## Integration Points

The file is the single source for UBSan flag names, default values, and help text consumed by runtime initialization and user-facing `UBSAN_OPTIONS` parsing.

## Risks

Changing names breaks existing environment option compatibility. Defaults directly affect sanitizer behavior, and descriptions are shown in help output.

## Test and Build Signals

Build signals are successful inclusion under each macro definition. Runtime signals include `UBSAN_OPTIONS=halt_on_error=1`, `print_stacktrace=1`, suppressions, report type summaries, and unsigned overflow silence matching the listed defaults and overrides.
