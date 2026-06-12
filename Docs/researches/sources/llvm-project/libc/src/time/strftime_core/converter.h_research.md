# Research: sources/llvm-project/libc/src/time/strftime_core/converter.h

## Purpose
Dispatches parsed `FormatSection` values to raw, numeric, string, composite, and placeholder timezone conversion paths for strftime output.

## Important APIs/Data Structures
`convert<WriteMode>(Writer*, const FormatSection&, const tm*)` is the central dispatcher. It calls `convert_int`, `convert_str`, and `convert_composite` and writes raw `%`, newline, and tab conversions directly.

## Control Flow
Raw sections are written unchanged. Known conversion bytes enter switch cases grouped by class; unsupported conversions write the original raw section, while `z` and `Z` currently write nothing because timezone support is not implemented.

## Dependencies
Direct includes are `hdr/types/struct_tm.h`, `src/__support/macros/config.h`, `src/stdio/printf_core/writer.h`, `src/time/strftime_core/core_structs.h`, `composite_converter.h`, `num_converter.h`, `str_converter.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/converter.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
Locale modifiers are intentionally ignored for the default locale. Timezone conversion silently emits zero characters, which is standards-tolerant when no timezone is determinable but is incomplete.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/converter.h` and focused libc tests that exercise the covered API paths and edge cases.
